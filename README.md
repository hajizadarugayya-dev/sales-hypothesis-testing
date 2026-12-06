# Satış datasında hipotez testi

Satış datasından çıxarılmış insight-ları **statistik hipotez testləri** ilə yoxlayan Python layihəsi. Pivot table-lar "nə görürük" sualına, hipotez testləri isə "bu fərq təsadüfi deyil ki?" sualına cavab verir.

> **Qeyd:** Data sintetikdir (simulyasiya olunmuş). Real şirkət məlumatı deyil, analiz təcrübəsi üçündür.

## Data
- Dövr: 01.01.2024 - 31.12.2025
- 20 000 satış sətri, 50 məhsul, 12 kateqoriya
- Fayl: `data/Satis_Datasi.xlsx`

## Metodologiya
- Gəlir analizlərində yalnız "Tamamlandı" statuslu sifarişlər götürülüb.
- Sifariş məbləği `Sifariş_ID` üzrə sətirlərin cəmidir.
- Əhəmiyyətlilik səviyyəsi α = 0.05; çox test aparıldığı üçün Bonferroni düzəlişi də göstərilib.
- Testlər data tipinə görə seçilib: Mann-Whitney U, Welch t-test, ANOVA, chi-square (müstəqillik və uyğunluq).
- p-value ilə yanaşı effekt ölçüləri (Cramér's V, rank-biserial, orta fərq) də hesablanıb.

## Nəticələr

| № | Hipotez | Test | p-value | Nəticə |
|---|---|---|---|---|
| H1 | Dekabr və Yanvar günlük gəliri fərqlidir | Mann-Whitney U | < 0.001 | Dekabr 36 570 AZN, Yanvar 22 219 AZN |
| H2 | 2025-in günlük gəliri 2024-dən fərqlidir | Welch t-test | 0.198 | +5.6%, **statistik əhəmiyyətli deyil** |
| H3 | Kondisioner satışı aylar üzrə bərabər deyil | Chi-square uyğunluq | < 0.001 | May-Avqust satışın 78%-i |
| H4 | Müştəri tipi ilə alış günü əlaqəlidir | Chi-square | < 0.001 | Həftəsonu payı: fərdi 37%, korporativ 2% |
| H5 | Korporativ sifariş fərdidən böyükdür | Mann-Whitney U | < 0.001 | Median 2 778 AZN və 599 AZN |
| H6a | Fərdi: endirim miqdara təsir edir | ANOVA | 0.581 | **Təsir yoxdur** |
| H6b | Korporativ: endirim miqdara təsir edir | Welch t-test | < 0.001 | 2.08 ədəd və 8.51 ədəd |
| H7 | Bahalı sifarişlərdə kredit payı fərqlidir | Chi-square | < 0.001 | 3.7% və 37.6% |
| H8 | Onlayn sifarişlərdə qaytarma fərqlidir | Chi-square | < 0.001 | 7.3% və 3.4% |

**Əsas nəticələr**
- Mövsümilik və kampaniyalar gəliri güclü dəyişir (Yeni il, kondisioner mövsümü).
- Fərdi və korporativ müştərilər fərqli davranır: alış günü və sifariş məbləği.
- Endirim fərdi müştərilərdə miqdarı artırmır; korporativdə endirimin olması vacibdir.
- 2025-in "5% artımı" statistik olaraq təsdiqlənmədi.

## Məhdudiyyətlər
- Data sintetikdir, nəticələri real biznesə ötürmək olmaz.
- Xərc datası olmadığı üçün endirim və onlayn strategiyası üzrə qərarlar tam deyil.
- Statistik əhəmiyyət biznes əhəmiyyəti demək deyil.

## İşə salmaq
```bash
pip install -r requirements.txt
jupyter notebook hipotez_testi_satis_datasi.ipynb
```

## Qovluq quruluşu
```
├── data/Satis_Datasi.xlsx
├── figures/                      # qrafiklər və dashboard şəkilləri
├── hipotez_testi_satis_datasi.ipynb
├── satis_hipotez_dashboard.pbix  # Power BI dashboard
├── results_summary.csv
├── requirements.txt
└── README.md
```
## Power BI Dashboard

![Satış Performansı və Hipotez Analizi](figures/dashboard.png)

![Hipotezlər Cədvəli](figures/hipotezler.png)
