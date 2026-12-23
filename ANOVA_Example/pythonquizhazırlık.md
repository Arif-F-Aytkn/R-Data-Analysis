# Python ile Veri Analizi - Vize Sonrası Cheatsheet

## 1. Hangi Testi Seçmeliyim? (Hızlı Karar Tablosu)

| Veri / Senaryo | Varsayım Sağlanıyorsa | Varsayım Bozulursa / Alternatif |
| :--- | :--- | :--- |
| **1 örneklem** ortalama testi | `ttest_1samp` | Dönüşüm / Nonparametrik |
| **2 bağımsız grup** ortalama | `ttest_ind(..., equal_var=True)` | Varyans eşit değilse `equal_var=False` (Welch) |
| **2 bağımlı grup** (önce-sonra) | `ttest_rel` | Dönüşüm / Nonparametrik |
| **3+ bağımsız grup** (1 faktör) | `f_oneway` veya `ols` + `anova_lm` | Varyans eşit değilse `anova_oneway(..., use_var='unequal')` (Welch); normal değilse `kruskal` |
| **3+ bağımsız grup** Post-hoc | `pairwise_tukeyhsd` | Varyans eşit değilse Games-Howell; `kruskal` sonrası `posthoc_dunn` |
| **3+ ölçüm** (aynı denek, tekrarlı) | `AnovaRM` / `pg.rm_anova` | Küresellik bozulursa `p_GG_corr` (Greenhouse-Geisser) |
| **2×2 bağımsız** kategorik | Tüm E_ij > 25: Pearson Ki-Kare (`correction=False`) | 5 ≤ E_ij ≤ 25: Yates (`correction=True`); E_ij < 5: `fisher_exact` |
| **2×2 bağımlı** (önce-sonra) | McNemar Testi | — |
| **r×c bağımsız** kategorik | Pearson Ki-Kare veya G² (`lambda_="log-likelihood"`) | Etki büyüklüğü: Cramér's V |

---

## 2. Olasılık Dağılımları ve Betimleyici İstatistik (Ders 7)

* **Rastgele Sayı Üretme (`numpy.random`)**
  * Normal: `np.random.normal(mu, sigma, size)`
  * Standart normal: `np.random.randn(satir, sutun)`
  * Düzgün (Uniform): `np.random.uniform(alt, ust, size)` / `np.random.rand(size)` ([0, 1))
  * Tam sayı: `np.random.randint(alt, ust, size)`
  * Örneklem çekme: `np.random.choice(kitle, size=n, replace=False)` (`replace=True` yerine koyarak)
* **Temel Olasılık Fonksiyonları (`scipy.stats`)**
  * **Binom** (`binom(n, p)`): `pmf(k, n, p)` → P(X=k), `cdf(k, n, p)` → P(X ≤ k), `rvs(n, p, size)` → rastgele veri
  * **Poisson** (`poisson(mu)`): `pmf(k, mu)`, `cdf(k, mu)`, `rvs(mu, size)` (Ortalama = Varyans = λ)
  * **Normal** (`norm(loc=mu, scale=sigma)`): `pdf(x, loc=mu, scale=sigma)` (yoğunluk), `cdf(x, loc=mu, scale=sigma)` (P(X ≤ x))
  * **Kuyruk & Aralık Kuralları:**
    * P(X > a) = 1 - cdf(a)
    * P(a ≤ X ≤ b) = cdf(b) - cdf(a)
    * Kesikli dağılımlarda P(X ≥ 5) = 1 - cdf(4) ve P(3 ≤ X ≤ 7) = cdf(7) - cdf(2)
* **Betimleyici İstatistik & Korelasyon**
  * Mod: `stats.mode(data)` | Değişim katsayısı: `stats.variation(data)` | Çarpıklık: `stats.skew(data)` | Özet: `stats.describe(data)`
  * Korelasyon: `np.corrcoef(x, y)[0, 1]` veya `cor, p = stats.pearsonr(x, y)`

---

## 3. Varsayım Testleri, Güven Aralığı ve t-Testleri (Ders 9)

* **Karar Kuralı:** `p < alpha` (genelde `0.05`) ise **H₀ reddedilir**.
* **Normallik Testleri** (H₀: Veri normal dağılıyor)
  * n < 50: `stat, p = shapiro(data)`
  * n > 50 (bilinen parametre): `kstest(data, 'norm', args=(mu, sigma))`
  * n > 50 (bilinmeyen parametre): Önce standartlaştır `z = (x - np.mean(x)) / np.std(x, ddof=1)`, sonra `kstest(z, 'norm')`
  * Büyük veri alternatifi (ders10): `stats.normaltest(data)` (D'Agostino K²)
* **Varyans Homojenliği** (H₀: Varyanslar eşit)
  * `stat, p = levene(grup1, grup2)` (3+ grup için `levene(*gruplar)`)
* **t-Testleri** (`alternative='two-sided' | 'greater' | 'less'`)
  * Tek örneklem: `ttest_1samp(data, popmean=100, alternative=...)`
  * Bağımsız iki örneklem: `ttest_ind(g1, g2, equal_var=True/False, alternative=...)`
  * Bağımlı iki örneklem: `ttest_rel(once, sonra)`
* **Güven Aralığı (Ortalama için)**
  * Kritik değer ile: `tkritik = stats.t.ppf(1 - alfa/2, df=n-1)` → `ort ± tkritik * (ss / np.sqrt(n))` (`ss = np.std(data, ddof=1)`)
  * Kısa yol: `stats.t.interval(0.95, df=n-1, loc=ort, scale=ss/np.sqrt(n))`
* **Sağa Çarpık Veride Dönüşümler**
  * Log: `np.log(x)` (0 varsa `np.log(x + 1)`) | Karekök: `np.sqrt(x)` | Küp kök: `x**(1/3)` | Ters: `1/x` | Box-Cox: `y_bc, lam = boxcox(x)` (0 varsa `x + 1`)

---

## 4. ANOVA, Karışık Modeller ve Tekrarlı Ölçümler (Ders 10 & 11)

* **Tek Yönlü ANOVA**
  * `scipy`: `F, p = f_oneway(gA, gB, gC)` veya `f_oneway(*gruplar)`
  * `statsmodels`:
    ```python
    model = ols('puan ~ C(yöntem)', data=df).fit()
    anova_tablo = sm.stats.anova_lm(model, typ=3)
    ```
  * Artıkların normalliği: `shapiro(model.resid)`
  * Welch ANOVA (varyanslar eşit değilse): `anova_oneway(df['puan'], df['yöntem'], use_var='unequal')`
  * Çoklu karşılaştırma: `pairwise_tukeyhsd(endog=df['puan'], groups=df['yöntem'], alpha=0.05)`
* **Nonparametrik Alternatif**
  * `H, p = kruskal(gA, gB, gC)` → Post-hoc: `sp.posthoc_dunn(df, val_col='puan', group_col='yöntem')`
* **İki Yönlü ANOVA & Rastgele/Karışık Etkiler**
  * İki yönlü (etkileşimli): `ols('puan ~ C(yöntem) * C(cinsiyet)', data=df2).fit()` (aynı: `C(yöntem) + C(cinsiyet) + C(yöntem):C(cinsiyet)`)
  * Rastgele/Karışık model: `mixedlm('puan ~ cinsiyet', data=df2, groups=df2['yöntem']).fit()`
* **Tekrarlı Ölçümler ANOVA (RM-ANOVA)**
  * `statsmodels`: `AnovaRM(data=df, depvar='puan', subject='id', within=['zaman']).fit()`
  * `pingouin`: `pg.rm_anova(dv='puan', within='zaman', subject='id', data=df, detailed=True, correction=True)`
  * Küresellik (Mauchly): `pg.sphericity(df, dv='score', subject='subject', within='time')` (ihlal varsa `p_GG_corr` yorumlanır)
  * Çok değişkenli normallik (geniş format gerekir): `df_wide = df.pivot(index='id', columns='zaman', values='puan')` → `pg.multivariate_normality(df_wide)`

---

## 5. Kategorik Veriler ve Olumsallık Tabloları (Ders 12)

* **Çapraz Tablo:** `tablo = pd.crosstab(df['deg1'], df['deg2'])`
* **Beklenen Frekans Formülü:** `E_ij = (R_i * C_j) / N` (`sonuc.expected_freq` ile kontrol edilir)
* **Test Fonksiyonları**
  * Pearson Ki-Kare: `chi2, p, dof, expected = chi2_contingency(tablo, correction=False)`
  * Yates düzeltmeli Ki-Kare: `chi2_contingency(tablo, correction=True)` *(varsayılan `True`'dur!)*
  * Fisher Kesin Testi (E_ij < 5): `sonuc = fisher_exact(tablo)` → `sonuc.pvalue`
  * Olabilirlik Oranı (G²): `chi2_contingency(tablo, lambda_="log-likelihood")`
* **İlişki Katsayıları ve Oranlar**
  * **Cramér's V** ([0, 1] arası, yönsüz): `association(tablo, method="cramer")`
  * **Ordinal ilişki:** `tau, p = kendalltau(df['Egitim'], df['Gelir'])`
  * **Odds Ratio / Risk Ratio:** `res = Table2x2(table)` → `res.oddsratio`, `res.riskratio`

---

## 6. Quizde En Çok Kaçan 4 Tuzak

1. `norm.pdf`/`cdf` içinde `scale` parametresi **varyans değil, standart sapmadır (σ)**.
2. `chi2_contingency(tablo)` çağrısında **`correction=True` (Yates) varsayılandır**; saf Pearson Ki-Kare için `correction=False` yazılmalıdır.
3. Örneklem standart sapması alırken **`ddof=1`** unutulmamalıdır.
4. `log` veya `boxcox` dönüşümünden önce veride **0 değeri varsa `+1` eklenmelidir**.
