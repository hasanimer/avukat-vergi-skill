<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Avukat Vergi Asistanı: makbuzdan beyannameye, kaynağıyla." src="assets/banner-light.svg" width="100%">
</picture>

<br/>

[![Paket kontrolü](https://img.shields.io/github/actions/workflow/status/hasanimer/avukat-vergi-skill/validate.yml?branch=main&style=flat-square&label=paket%20kontrol%C3%BC&labelColor=0f1b33)](https://github.com/hasanimer/avukat-vergi-skill/actions/workflows/validate.yml)
![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-D97757?style=flat-square&labelColor=0f1b33)
![Python](https://img.shields.io/badge/Python-3.9%2B%20%C2%B7%20yaln%C4%B1z%20stdlib-3776AB?style=flat-square&labelColor=0f1b33)
![Güncellik](https://img.shields.io/badge/g%C3%BCncellik-01.01.2027-c99a3b?style=flat-square&labelColor=0f1b33)
[![Lisans](https://img.shields.io/badge/lisans-MIT-2ea44f?style=flat-square&labelColor=0f1b33)](LICENSE)

**[Kurulum](#-kurulum)** · **[Örnekler](#-örnekler)** · **[Ne sorabilirsiniz?](#-ne-sorabilirsiniz)** · **[Kaynaklar](#-kaynaklar)** · **[Yol haritası](#-yol-haritası)**

</div>

<br/>

Serbest çalışan avukatın **kendi** vergi işleri için bir Claude Code skill'i:
- **Makbuz:** e-SMM'de stopaj, KDV ve tevkifat hesabı.
- **Vekâlet ücreti:** karşı taraf vekâlet ücretinde makbuzun kime kesileceği.
- **Ek gelirler:** CMK ve adli yardım ücretleri.
- **Vergi ve giderler:** geçici vergi, yıllık beyan ve gider yazma.

Her cevap bir **GİB rehberi sayfasına, özelgeye ya da mevzuat maddesine** dayanır. Hesaplar ise kuruşu kuruşuna doğrulanmış betiklerle yapılır.

<table>
<tr>
<td align="center" width="25%"><h3>590</h3><sub>GİB Serbest Meslek Kazancı Rehberi<br/>(Şubat 2026), sayfa referanslı</sub></td>
<td align="center" width="25%"><h3>450+</h3><sub>avukatlıkla ilgili GİB özelgesi tarandı;<br/>381'i tam metniyle pakette</sub></td>
<td align="center" width="25%"><h3>2027</h3><sub>tarife, had ve cezalar<br/>337 GVGT · 602 VUK GT · 72 DVK GT</sub></td>
<td align="center" width="25%"><h3>158 ✓</h3><sub>öz-sınama + 12 senaryo testi<br/>(bağımsız hakem: 9,1/10)</sub></td>
</tr>
</table>

## ✦ Ne yapar?

<table>
<tr>
<td width="50%" valign="top">

### 01 · Makbuz hesabı
e-SMM'yi dört başlangıç noktasından çıkarır: brüt, net, tahsil edilecek tutar veya **KDV dahil vekâlet ücreti**.
- %20 stopaj
- %20 ya da %10 KDV
- Kamu alıcılarda **5/10 KDV tevkifatı**. Tevkifat sınırı işlem tarihine göre otomatik seçilir.

</td>
<td width="50%" valign="top">

### 02 · e-SMM arşiv denetimi
GİB'den indirdiğiniz XML arşivini (zip ya da klasör) okur ve ay ile çeyrek toplamlarını çıkarır. Şunları yakalar:
- Eksik ya da gereksiz tevkifat
- Gerçek kişiden kesilmiş stopaj
- %10 olması gereken KDV
- Yurt dışındaki alıcı

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 03 · Vekâlet ücreti → makbuz
AAÜT'ye göre nispi ve maktu ücreti hesaplar (md. 11, 13, 16), sonra vergiye çevirir:
- Tevkifatı kim yapar?
- Makbuz kime kesilir?
- Kararda "KDV hariç" yazmıyorsa KDV iç yüzdeyle nasıl ayrılır?

</td>
<td width="50%" valign="top">

### 04 · Geçici ve yıllık vergi
**Kümülatif** geçici vergiyi stopaj mahsubuyla hesaplar. Yıllık beyanda şunları uygular:
- İndirim sınırları
- %5 uyum indirimi
- Mahsup ve iade

</td>
</tr>
</table>

## ✦ Nasıl çalışır?

```mermaid
flowchart LR
    Q["Soru, makbuz<br/>veya e-SMM arşivi"]:::in --> S{"SKILL.md<br/><i>yönlendirme</i>"}:::core
    S -- kural --> R["references/<br/>vekalet · kdv · giderler<br/>parametreler · aaut"]:::ref
    S -- hesap --> P["scripts/<br/>smm_hesap · aaut_hesap"]:::py
    R --> A["Kaynaklı cevap<br/><i>Rehber s. · GVK md. · özelge</i>"]:::out
    P --> A
    K[("GİB Rehberi 590<br/>Özelgeler · AAÜT<br/>337 GVGT · 602 VUK GT")]:::src -. dayanak .-> R

    classDef in fill:#f8f5ec,stroke:#b8862b,color:#0f1b33
    classDef core fill:#0f1b33,stroke:#0f1b33,color:#f5f7fb
    classDef ref fill:#eef2f8,stroke:#4a5876,color:#0f1b33
    classDef py fill:#eef2f8,stroke:#3776AB,color:#0f1b33
    classDef out fill:#c99a3b,stroke:#a8761c,color:#0f1b33
    classDef src fill:#ffffff,stroke:#9aa6bd,color:#4a5876,stroke-dasharray: 4 3
```

## ⚡ Kurulum

> **Gerekenler:** Claude Code ve Python 3.9+. Betikler yalnız standart kütüphaneyi kullanır; API anahtarı gerekmez.

```bash
git clone https://github.com/hasanimer/avukat-vergi-skill.git ~/.claude/skills/avukat-vergi
```

Kurulumu doğrulayın:

```bash
cd ~/.claude/skills/avukat-vergi && python3 scripts/smm_hesap.py test && python3 scripts/aaut_hesap.py test
```

> [!TIP]
> Muhasebe klasörünüzü, e-SMM arşivinizin yolunu ve vergi dairenizi `references/kullanici-profili.local.md` dosyasına yazın. Skill bu dosyayı okur; dosya `.gitignore` ile depo dışında kalır. Şablon: [`kullanici-profili.ornek.md`](references/kullanici-profili.ornek.md).

## 🧾 Örnekler

<details open>
<summary><b>CMK makbuzu</b>: Başsavcılığa KDV dahil 14.400 TL (2026 tevkifat sınırı 12.000 TL aşılıyor; 2027'de sınır 15.000 TL)</summary>

```console
$ python3 scripts/smm_hesap.py makbuz --kdv-dahil 14400 --kdv-tevkifat 5/10
┌────────────────────────────────────────────────────┐
│ Brüt ücret (KDV hariç)                   12.000,00 │
│ GV stopajı %20                           −2.400,00 │
├────────────────────────────────────────────────────┤
│ Net ücret                                 9.600,00 │
│ KDV %20                                   2.400,00 │
│ KDV tevkifatı (5/10)                     −1.200,00 │
├────────────────────────────────────────────────────┤
│ Tahsil edilecek                          10.800,00 │
└────────────────────────────────────────────────────┘
  GV stopajı %20: ödeyen keser, muhtasarla beyan eder
  KDV tevkifatı (5/10): alıcı 2 No.lu KDV ile beyan eder; genel bütçeli idare (ör. Başsavcılık) beyanname vermez, gelir kaydeder (KDV GUT I/C-2.1.1.1)
  KDV dahil makbuz toplamı: 14.400,00 · KDV1'de beyan edilecek KDV: 1.200,00
```

</details>

<details>
<summary><b>Karşı taraf vekâlet ücreti</b>: 250.000 TL'lik asliye hukuk davası, borçlu bir şirket (03.11.2026 tarifesi)</summary>

```console
$ python3 scripts/aaut_hesap.py karsi-taraf 250000 --mahkeme asliye
Vekalet ücreti: 62.000,00 TL (KDV dahil kabul — 311 GVGT md.25/5)
  (İş adli yardım, aile/tüketici/çocuk mahkemesi, vesayet veya iş uyuşmazlığında dava şartı arabuluculuk kapsamındaysa KDV %10'dur: --kdv 10)
  e-SMM brüt (KDV hariç): 51.666,67
  KDV %20: 10.333,33
  GV stopajı: 10.333,33
  KDV tevkifatı: 0,00
  Avukata ödenecek: 51.666,67
  Makbuz: borçlu (davayı kaybeden) adına; icra müdürlüğüne nüsha gerekmez (311 GVGT md.26).
  (Borçlu ücreti müvekkile ödediyse, makbuz ödemeyi yapan müvekkil adına kesilir (md.26/5); teminat, haciz veya kefil yoluyla tahsilde tevkifat yapılmaz (md.25/6).)
NOT: Nispi ücret (40.000,00) maktu ücretin (62.000,00) altında: maktu uygulanır (md.13/1).
NOT: Mahkeme tarifedeki miktarın 3 katına kadar hükmedebilir (md.3/1); bu asgari tutardır.
NOT: Tarife: AAÜT, RG 03/11/2026-33419. Hüküm tarihindeki tarife uygulanır (md.21); başka tarih için --hukum-tarihi verin.
```

</details>

<details>
<summary><b>Geçici vergi</b>: kümülatif hesap; stopaj ve önceki ödemeler mahsup edilir</summary>

```console
$ python3 scripts/smm_hesap.py gecici --donem 400000,90000,20000 --donem 350000,80000,15000 --donem 420000,95000,10000
Dönem     Küm. matrah   Hesaplanan  Küm. stopaj  Önce ödenen    ÖDENECEK
Ç1         310.000,00    46.500,00    20.000,00         0,00   26.500,00
Ç2         580.000,00    87.000,00    35.000,00    26.500,00   25.500,00
Ç3         905.000,00   135.750,00    45.000,00    52.000,00   38.750,00
Oran %15; kesilen stopaj ve önceki dönemlerde ödenen geçici vergi mahsup edilir (Rehber s.28-29).
```

</details>

<details>
<summary><b>e-SMM arşiv denetimi</b>: <code>examples/ornek-esmm</code> (uydurma verilerle)</summary>

```console
$ python3 scripts/smm_hesap.py esmm-ozet examples/ornek-esmm

== AYLIK ==
dönem      adet           brüt          KDV   KDV tevk.   beyan KDV*    GV stopaj         tahsil
2026-02       1       5.753,33     1.150,67        0,00     1.150,67     1.150,67       5.753,33
2026-03       1      12.000,00     2.400,00    1.200,00     1.200,00     2.400,00      10.800,00
2026-05       1      50.000,00    10.000,00        0,00    10.000,00    10.000,00      50.000,00
2026-07       1      25.000,00     5.000,00        0,00     5.000,00     5.000,00      25.000,00
2026-08       1      15.000,00     3.000,00        0,00     3.000,00     3.000,00      15.000,00
2026-09       1      20.000,00     4.000,00        0,00     4.000,00         0,00      24.000,00

== ÇEYREK (geçici vergi dönemi) ==
dönem      adet           brüt          KDV   KDV tevk.   beyan KDV*    GV stopaj         tahsil
2026-Ç1       2      17.753,33     3.550,67    1.200,00     2.350,67     3.550,67      16.553,33
2026-Ç2       1      50.000,00    10.000,00        0,00    10.000,00    10.000,00      50.000,00
2026-Ç3       3      60.000,00    12.000,00        0,00    12.000,00     8.000,00      64.000,00
* beyan KDV: KDV1'de ödenecek hale gelen kısım (hesaplanan − alıcının tevkif ettiği KDV). Tevkif edilen KDV'yi alıcı 2 No.lu KDV ile beyan eder; genel bütçeli idareler (ör. Başsavcılık) beyanname vermez, doğrudan gelir kaydeder (KDV GUT I/C-2.1.1.1).

== UYARILAR ==
ORN2026000000002 2026-03-12 ÖRNEK CUMHURİYET BAŞSAVCILIĞI: bilgi: 5/10 KDV tevkifatı uygulanmış (KDV dahil 14.400,00 > 12.000,00); makbuz birden fazla dosyayı kapsıyorsa her dosyanın ayrı ayrı sınırı aşıp aşmadığını kontrol edin (özelge 30159)
ORN2026000000004 2026-07-01 ÖRNEK MÜVEKKİL: gerçek kişi alıcıda stopaj var — alıcı GVK 94/1'de sayılan tacir/serbest meslek erbabı değilse veya ödemeyi bu faaliyetiyle ilgisiz (kişisel) bir iş için yapıyorsa stopaj yapılmaz (özelge 23620)
ORN2026000000004 2026-07-01 ÖRNEK MÜVEKKİL: aile/tüketici/çocuk mahkemesi, vesayet veya adli yardım işi: KDV %10 olabilir (2007/13033 BKK (II) 32; özelge 32149, 38775) — kontrol edin
ORN2026000000005 2026-08-20 ÖRNEK CUMHURİYET BAŞSAVCILIĞI: kamu alıcı ve KDV dahil 18.000,00 > 12.000,00: 5/10 KDV tevkifatı beklenirdi (KDV GUT I/C-2.1.3.2.13) — makbuz birden fazla dosyayı kapsıyorsa sınırı dosya bazında kontrol edin (GİB arabuluculukta dosya bazında uyguladı: özelge 30159)
ORN2026000000006 2026-09-03 ÖRNEK YURTDIŞI MÜVEKKİL: alıcı adresi Almanya: hizmetten yurt dışında faydalanılıyorsa KDVK 11/1-a istisnası değerlendirilmeli (Türkiye'deki taşınmaz/dava için genelde KDV'li)
```

</details>

## 💬 Ne sorabilirsiniz?

| Konu | Örnek soru |
|---|---|
| **Makbuz** | *"Gerçek kişi müvekkilden net 10.000 TL eline geçecek şekilde makbuz keseceğim; brüt ne olmalı?"* |
| **Vekâlet ücreti** | *"Borçlu şirket vekâlet ücretini icraya yatırdı ama stopaj kesmedi. Makbuzu kime keserim, beyanda ne olur?"* |
| **KDV'nin doğması** | *"Ücretsiz aldığım dava kesinleşti; KDV ödeyecek miyim, makbuzu nasıl düzenlerim?"* |
| **CMK / adli yardım** | *"Çocuk mahkemesindeki CMK görevim için KDV kaç? Baroya keseceğim adli yardım makbuzunda tevkifat var mı?"* |
| **Tevkil / ortak vekâlet** | *"Tevkil ücretimin makbuzunu kime keserim? Ortak takip ettiğimiz işin ücretini nasıl belgeleriz?"* |
| **Giderler** | *"Ev-ofis kiramı, aracımı ve baro aidatımı nasıl gider yazarım?"* |
| **Beyan** | *"2027 birinci dönem geçici vergimi hesapla."* · *"%5 uyum indiriminden yararlanabilir miyim?"* |
| **Arşiv** | *"Şu e-SMM XML arşivini özetle ve hataları göster."* |

<details>
<summary><b>Komut referansı</b></summary>

```text
scripts/smm_hesap.py makbuz       --brut | --net | --tahsil | --kdv-dahil  [--stopaj 20|17|0] [--kdv 20|10] [--kdv-tevkifat 5/10]
scripts/smm_hesap.py vergi        <matrah> [--yil 2027] [--ucret]
scripts/smm_hesap.py gecici       --donem hasılat,gider,stopaj   (her çeyrek için bir kez)
scripts/smm_hesap.py yillik       --yil 2026 --hasilat … --gider … --bagkur … --tevkifat … [--uyum-indirimi] [--json]
scripts/smm_hesap.py esmm-ozet    <arşiv.zip | klasör | dosya.xml> [--yil 2027] [--csv çıktı.csv]
scripts/smm_hesap.py parametre    --yil 2027
scripts/aaut_hesap.py karsi-taraf <değer> --mahkeme asliye [--tur dava|icra|arabuluculuk-anlasma] [--odeme-suresinde]
scripts/aaut_hesap.py karsi-taraf --hukmedilen 45000 [--kdv 10] [--kdv-haric] [--odeyen-gercek-kisi] [--kdv-tevkifat 5/10]
scripts/aaut_hesap.py maktu | nispi <değer>
scripts/ozelge_guncelle.py        [--terim avukat] [--sadece-yeni] | --tara ["süzgeç"] [--metinde] | --id 23645,26485
```

</details>

## 📚 Kaynaklar

| | Kaynak | Skill'deki yeri |
|:---:|---|---|
| 📘 | GİB, *Serbest Meslek Kazancı Elde Eden Mükellefler İçin Vergi Rehberi*, Şubat 2026, Yayın No 590 | [`rehber-590-avukat.md`](references/rehber-590-avukat.md) |
| 🧮 | 337 Seri No.lu GVGT · 602 Sıra No.lu VUK GT · 72 Seri No.lu DVK GT · 100 Seri No.lu Harçlar GT (RG 31.12.2026, 33477 5. Mük.; 2026 için 332 GVGT · 588 VUK GT · 71 DVK GT) | [`parametreler.md`](references/parametreler.md) |
| ⚖️ | Avukatlık Asgari Ücret Tarifesi: RG 03.11.2026, 33419 (güncel) ve RG 04.11.2025, 33067 (02.11.2026'ya kadarki hükümler; değişiklikler 08.01.2026 ve 28.03.2026); önceki hükümler için RG 03.10.2024, 32681 ve RG 21.09.2023, 32316 | [`aaut.md`](references/aaut.md) |
| 🧾 | KDV GUT I/C-2.1.3.2.13 ve I/C-2.1.3.4.1 · Seri 36, 50 ve 59 · 2007/13033 BKK (II) 32 | [`kdv.md`](references/kdv.md) |
| 📄 | GVK 94/3 · 311 Seri No.lu GVGT md. 25–26 · GİB özelgeleri | [`vekalet-ucreti.md`](references/vekalet-ucreti.md) |
| 🧾 | e-SMM, akdi ücret, masraf avansı, tahsil zamanı · 509 Sıra No.lu VUK GT | [`smm-belge-duzeni.md`](references/smm-belge-duzeni.md) |
| 🤝 | Arabuluculuk, CMK ve adli yardım, bilirkişilik, kayyımlık, hakemlik, telif | [`ek-faaliyetler.md`](references/ek-faaliyetler.md) |
| 🏠 | GVK 68 giderleri: ev-ofis, binek araç, Bağ-Kur, personel, kira stopajı | [`giderler.md`](references/giderler.md) |
| 🪪 | Mükellefiyet, genç girişimci (GVK mük. 20), arızi kazanç, iade ve mahsup | [`mukellefiyet-istisna.md`](references/mukellefiyet-istisna.md) |
| 🔏 | Damga vergisi (71 ve 72 Seri No.lu DVK GT) ve harçlar (100 Seri No.lu Harçlar GT) | [`damga-harc.md`](references/damga-harc.md) |
| 🧩 | Özel durumlar: TBB munzam emeklilik, yurt dışı meslektaş, tazminat, ortaklık | [`diger.md`](references/diger.md) |
| 🗂 | 381 GİB özelgesinin tam metni ve dizini | [`ozelgeler/DIZIN.md`](references/ozelgeler/DIZIN.md) |
| 🎓 | TBB Eğitim Merkezi, *Avukatın Vergilendirilmesi* çevrim içi eğitimi (Av. Oğuzhan Aslan, 2025). Uygulama notları, güncel mevzuatla karşılaştırmalı | [`uygulama-notlari.md`](references/uygulama-notlari.md) |

<details>
<summary><b>Doğrulama: Rehber örnekleri kuruşu kuruşuna</b></summary>

`python3 scripts/smm_hesap.py test` komutu Rehber'deki sayısal örnekleri yeniden hesaplar:

| Örnek | Konu | Rehber | Skill |
|---|---|---:|:---:|
| C | Avukat; %5 uyum indirimi, ödenecek | 903.945 TL | ✓ |
| 1 | Avukat; konut kirası, mesken istisnası yok | 1.164.300 TL | ✓ |
| 2 | Doktor; sağlık sigortası indirimi | 486.175 TL | ✓ |
| 3 | Mimar; telif istisnası ve bağış | 669.400 TL | ✓ |
| 4 | SMMM; engellilik indirimi | 705.170 TL | ✓ |
| 5 | Diş hekimi; iş yeri kirası | 1.672.240 TL | ✓ |
| 6 | Ressam; telif sınırı aşımı | 426.950 TL | ✓ |
| 7 | Avukat; ev-ofis, telif, Bağ-Kur, %5 indirim | 273.860,50 TL | ✓ |

Ayrıca şunlar sınanır:
- 2026 (332 GVGT) ve 2027 (337 GVGT) tarifelerinin sabit tutarları, uyum indirimi ve engellilik indirimi
- UHAP CMK dökümü (iç yüzde ve 5/10 tevkifat)
- AAÜT nispi ve maktu hesapları (2023, 2024, 2025 ve 2026 tarifeleri), hüküm tarihine göre tarife seçimi
- Girdi hataları: değersiz dava, bilinmeyen mahkeme, belirsiz oran, bozuk belge tarihi
- Alıcı sınıflaması: banka, sigorta, belediye, şirketin bölge müdürlüğü

CI bu testleri ve `scripts/depo_denetim.py` tutarlılık denetimini her push'ta çalıştırır.

**Senaryo testi.** 12 gerçekçi avukat sorusu (CMK, çocuk mahkemesi %10 KDV, belediye aleyhine vekalet ücreti, icraya stopajsız yatırma, ücretsiz iş, geçici vergi, ev-ofis ve binek araç, bilirkişilik, yurt dışı müvekkil, arabuluculuk, tevkil) yalnız skill kullanılarak cevaplandı ve bağımsız bir hakem ajanı cevap anahtarı ile özelge metinlerine göre puanladı. Ortalama **9,1/10**; hiçbir anahtar maddede yanlış sonuç yok. Hakemlerin ve dosyalar arası denetçinin bulguları birincil kaynakla doğrulanarak işlendi; en zayıf dört senaryo yeniden sınandığında ortalama **9,6/10** oldu.

</details>

## 🗺 Yol haritası

- [x] GİB Rehberi 590: avukat odaklı özet ve tam metin
- [x] 2026 parametreleri: tarife, had, ceza, damga vergisi, Bağ-Kur
- [x] AAÜT tabloları (03.11.2026 ve 04.11.2025 tarifeleri yan yana), değişiklikleri ve vergiye çeviri; hüküm tarihine göre tarife seçimi
- [x] KDV tevkifatı, CMK ve adli yardım: birincil kaynaktan doğrulanmış bulgular
- [x] Hesap araçları ve e-SMM XML arşiv denetimi
- [x] TBB eğitiminden uygulama notları, güncel mevzuatla karşılaştırmalı
- [x] Özelge sentezi: e-SMM ve belge düzeni, giderler, yan faaliyetler (arabuluculuk, bilirkişilik, kayyımlık), mükellefiyet, damga vergisi
- [x] Gerçekçi avukat senaryolarıyla değerlendirme seti ve dosyalar arası tutarlılık denetimi
- [x] Kasım 2026 AAÜT güncellemesi (RG 03.11.2026-33419)
- [x] Depo tutarlılık denetimi (`scripts/depo_denetim.py`): atıflar, özelge sayısı, betik–referans tutar uyumu, README örnek çıktıları
- [x] Aralık 2026 güncellemesi: e-SMM iptal ve düzeltme usulü, kısmi tevkifattan doğan KDV iadesi, emekli avukatın SGDP durumu, binek araç MTV'si, 2023 ve 2024 AAÜT tarifeleri, atıf yapılan bütün özelgelerin arşive alınması
- [x] Ocak 2027 parametre güncellemesi: 337 GVGT, 602–603 VUK GT, 72 DVK GT, 100 Harçlar GT, 58 VİVK GT, 59 KDV GUT, 2027 asgari ücret ve mesleki tarifeler (CMK, arabuluculuk, bilirkişilik, uzlaştırmacı, hakem) birincil Resmî Gazete metinlerinden [parametreler dosyasına](references/parametreler.md), referanslara ve hesap betiklerine işlendi.
- [ ] 2027 bekleyen duyurular: 252 Seri No.lu GVGT 2027 nakden ve YMM iade hadleri (GİB duyurusu), 2027 SGK Bağ-Kur prim genelgesi ve 2027 GİB Serbest Meslek Kazancı Vergi Rehberi yayımlandığında güncelle.
- [ ] Açık konular: vergi mükellefi olmayan müvekkilde e-SMM iptalinin onayı ve mükellef müvekkile ücret iadesinin belgesi için e-SMM'ye özgü GİB görüşü (şimdilik fatura özelgelerinden kıyas), serbest meslek erbabı müvekkile iadede düzenlenecek belge, 2025'te başlayan genç girişimcilerin Bağ-Kur desteği, avukata özgü KDV iadesi özelgesi

## ⚠️ Uyarı

> [!WARNING]
> Bu skill bilgi amaçlıdır; mali müşavirlik ya da hukuki görüş yerine geçmez.
> - **Özelgeler yalnızca talep eden mükellefi bağlar** (VUK 413).
> - Tutar ve oranlar her yıl değişir. Beyan ve ödeme öncesinde güncel tebliğleri ve GİB duyurularını kontrol edin.

## Lisans

Kod ve özgün metinler [MIT](LICENSE) lisanslıdır. GİB yayınları, Resmî Gazete metinleri ve özelgeler resmî belgelerdir; kaynak gösterilerek alıntılanmıştır.

Bu beceriyi kullandığınız çalışmalarda [Avukat Vergi Skill](https://github.com/hasanimer/avukat-vergi-skill) bağlantısını paylaşarak atıf yapmanızı rica ederiz.

<div align="center">
<br/>
<sub>Av. Hasan İmer Akın tarafından, Claude Code ile hazırlandı · <a href="https://github.com/hasanimer">@hasanimer</a></sub>
</div>
