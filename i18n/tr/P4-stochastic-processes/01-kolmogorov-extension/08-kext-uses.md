---
title: "Rastgele diziler iş başında"
source: content/P4-stochastic-processes/01-kolmogorov-extension/08-kext-uses.md
source_hash: "4415ccf2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@cor:kext-existence ve @thm:kext-ionescu-tulcea bu cildin başlıca rastgele dizilerini kurar. Kolmogorov 0-1 yasası (@thm:indep-kolmogorov-01), $\mathbb{R}^{\mathbb{N}}$ üzerindeki her çarpım dağılımı için geçerlidir. Bütün çarpanlar eşit olduğunda Hewitt-Savage yasası (@thm:indep-hewitt-savage) da geçerlidir. $e^{-\lvert s - t \rvert}$ kovaryansı, Bölüm 9'un incelediği durağan Ornstein-Uhlenbeck sürecini verir. Bölüm 2, @thm:kext-ionescu-tulcea teoreminin zincirlerinden başlar. Burada bir dizi türüne daha bakıyoruz.

## Değiştirilebilir diziler

Bir $S$ Polonya uzayında değer alan bir $(X_n)_{n \ge 1}$ dizisi, her $n$ ve $\{1, \ldots, n\}$'nin her $\sigma$ permütasyonu için $(X_{\sigma(1)}, \ldots, X_{\sigma(n)})$'nin dağılımı $(X_1, \ldots, X_n)$'ninkiyle aynı olduğunda değiştirilebilirdir. Terimleri bağımsız ve aynı dağılımlı olan diziler değiştirilebilirdir. Onların karışımları da öyledir: rastgele bir $\lambda$ dağılımı çekin, sonra $\lambda$ dağılımlı bağımsız terimler çekin.

@ex:kext-polya-kernels içindeki Pólya torbası böyle bir karışımdır. Burada $X_n$, $n$-inci çekiliştir, dolayısıyla ilk çekiliş $X_1$'dir. O örnek $0$ anında başlar ve ilk çekilişe $X_0$ der. Çekilişleri değiştirilebilirdir, çünkü $k$ tanesi kırmızı olan $n$ çekilişlik bir dizinin olasılığı, her sırada, $k! \, (n - k)! / (n + 1)!$'dir. @eq:mconv-beta-binomial gereğince kırmızı topların oranı, düzgün dağılımlı bir $\Theta$ limitine yakınsar. $\Theta = \theta$ verildiğinde çekilişler, kırmızı olasılığı $\theta$ olan bağımsız madenî paralardır (@eq:mconv-mixture). @fig:kext-exchangeable içindeki resim, on çalıştırma için bu oranı ve limitinin dağılımını gösterir.

::: figure fig:kext-exchangeable {fig=p4-kext-exchangeable width=1.0 panels=2}
Bir kırmızı ve bir siyah topla başlayan Pólya torbasının simüle edilmiş çalıştırmaları, numpy tohumu $5$ ile. (a) On çalıştırma için $2000$ çekiliş boyunca kırmızı topların oranı; her biri kendi rastgele limitinde oturur. (b) $5000$ çalıştırmada $2000$ çekilişten sonraki oranın bir histogramı ve düzgün yoğunluk.
:::

Go fonksiyonu `PolyaFraction` torbayı çalıştırır, `KSUniform` ise bir $F_n$ ampirik dağılım fonksiyonunun düzgün dağılıma $\sup_x \lvert F_n(x) - x \rvert$ Kolmogorov uzaklığını hesaplar. $1$ tohumuyla, $10^5$ çekilişlik $10^4$ çalıştırmada ilk beş oran $0.1253$, $0.5438$, $0.0893$, $0.6746$ ve $0.4954$'tür. $10^4$ oranın düzgün dağılıma Kolmogorov uzaklığı $0.0057$'dir.

De Finetti teoremi, her değiştirilebilir dizinin böyle bir karışım olduğunu söyler. P3, değerleri $\{0, 1\}$'de olan diziler için ispatın taslağını verdi (@prop:mconv-de-finetti). Polonya uzayları için biçimi şudur. Her $\omega$ için $\Lambda_\omega$, $S$ üzerinde bir dağılım olsun ve $\omega \mapsto \Lambda_\omega(B)$ rastgele değişkeni için $\Lambda(B)$ yazalım.

::: proposition prop:kext-de-finetti (De Finetti teoremi) {lean="none: Mathlib has no exchangeable sequences and no de Finetti theorem"}
$(X_n)_{n \ge 1}$, bir $S$ Polonya uzayında değer alan değiştirilebilir bir dizi ve $\mathcal{E}_X$, @def:indep-exchangeable tanımındaki gibi tanımlanan, onun değiştirilebilir σ-cebiri olsun. O zaman $S$ üzerindeki dağılımlardan oluşan öyle bir $(\Lambda_\omega)$ ailesi vardır ki her $B$ Borel kümesi için $\Lambda(B)$, $\mathcal{E}_X$'e göre ölçülebilirdir ve her $n$ ve bütün $B_1, \ldots, B_n$ Borel kümeleri için
$$ \mathbb{P}(X_1 \in B_1, \ldots, X_n \in B_n \mid \mathcal{E}_X) = \Lambda(B_1) \cdots \Lambda(B_n) \quad \text{hemen hemen kesin olarak.} $$ {#eq:kext-de-finetti}
Hemen hemen her $\omega$ için $\Lambda_\omega$, $\frac1n \sum_{k \le n} \delta_{X_k(\omega)}$ ampirik dağılımlarının zayıf limitidir.
:::

Teoremi ispatlamıyoruz. İspat, @prop:mconv-de-finetti önermesinin taslağındaki gibi, P3, Bölüm 11'in geriye doğru martingallerini kullanır [@durrett2019, Bölüm 4]. @eq:kext-de-finetti gereğince, hemen hemen her $\omega$ için, dizinin $\mathcal{E}_X$ verildiğindeki koşullu dağılımının sonlu boyutlu dağılımları, @cor:kext-existence içindeki $\Lambda_\omega^{\otimes \mathbb{N}}$ çarpım dağılımınınkilerdir ve bunlar, @prop:kext-fdd-determine gereğince, onun dağılımını belirler. Dağılımı $\nu$ olan bağımsız bir dizi için Hewitt-Savage yasası $\mathcal{E}_X$'i aşikâr yapar ve o zaman hemen hemen her $\omega$ için $\Lambda_\omega = \nu$'dür. Pólya torbası için, hemen hemen her $\omega$ için $\Lambda_\omega$, kırmızı olasılığı $\Theta(\omega)$ olan madenî paradır.

::: check chk:kext-uses
1. Pólya torbası için $\mathbb{P}(X_1 = 1, X_2 = 1)$ değerini bulun ve ilk iki çekilişin bağımsız olmadığını gösterin.
2. $\lambda_1$ ve $\lambda_2$, $S$ üzerinde dağılımlar olsun. Her birini $\frac12$ olasılıkla olmak üzere $\lambda_1$ ya da $\lambda_2$'yi çekin, sonra o dağılıma sahip bağımsız terimler çekin. Dizinin değiştirilebilir olduğunu gösterin.
3. Madde 2'deki dizide iki dağılım birbirinden farklıysa $\mathcal{E}_X$'in hangi olayı $\lambda_1$'i $\lambda_2$'den ayırt eder?
:::
