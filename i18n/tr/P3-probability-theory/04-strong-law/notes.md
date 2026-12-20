---
title: Notlar
source: content/P3-probability-theory/04-strong-law/notes.md
source_hash: "f3018207"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Émile Borel, 1909'da hilesiz madenî paralar için güçlü yasayı, hemen hemen her sayının her ikili basamağının sıklığının $\frac12$ olduğu biçimde ispatladı [@borel1909]. Francesco Paolo Cantelli bunu 1917'de dördüncü momentleri sınırlı bağımsız değişkenlere genişletti [@cantelli1917]. Aleksandr Khinchin, 1924'te yazı tura yürüyüşünün salınımlarının kesin büyüklüğünü buldu. Bu, yinelenmiş logaritma yasasının ilk örneğidir [@khinchin1924].

Khinchin ve Andrey Kolmogorov 1925'te, varyansları toplanabilir olan bağımsız merkezlenmiş değişkenlerin bir serisinin hemen hemen kesin yakınsadığını ispatladı [@khinchinkolmogorov1925]. Kolmogorov, maksimal eşitsizliğini ve üç seri teoremini 1928'de ispatladı [@kolmogorov1928]. $\sum_n \operatorname{Var}(X_n) / n^2 < \infty$ olan değişkenler için güçlü yasasını ise 1930 tarihli bir notta ispatladı [@kolmogorov1930]. Aynı notta, sonlu ortalamalı bağımsız ve aynı dağılımlı değişkenler için güçlü yasayı duyurdu. Bu yasayı ve karşıtını 1933 tarihli Grundbegriffe kitabında ispatladı [@kolmogorov1933]. Philip Hartman ve Aurel Wintner, 1941'de yinelenmiş logaritma yasasını sonlu varyanslı bütün bağımsız ve aynı dağılımlı dizilere genişletti [@hartmanwintner1941].

Valery Glivenko 1933'te, sürekli bir dağılımdan alınan bir örneklemin ampirik dağılım fonksiyonunun düzgün yakınsadığını ispatladı. Cantelli aynı yıl sürekliliği koşuldan çıkardı [@glivenko1933; @cantelli1933]. Claude Shannon 1948'de bir kaynağın entropisini tanımladı ve tipik dizileri kullanarak bunun, kaynağın kodlanabildiği hız olduğunu gösterdi [@shannon1948]. Nasrollah Etemadi, 1981'de ikişerli bağımsızlıkla güçlü yasanın kısa ispatını verdi [@etemadi1981].

## Buradan nereye

Bölüm 7, Lindeberg ve Feller'in merkezî limit teoremini ispatlar. Bu teorem, sabit bir $n$ için $S_n$'nin $\sqrt{n}$ büyüklüğünde olduğunu verir. Bu bölüm ise $S_n / n$'nin büyüklüğünü bütün yol boyunca verir. Bölüm 10, aynı ilk çıkış yöntemiyle @thm:slaw-maximal içindeki maksimal eşitsizliği martingaller için Doob eşitsizliğine genişletir. Bölüm 11, $L^2$'de sınırlı bir martingalin hemen hemen kesin yakınsadığını ispatlar. Bu sonuç @thm:slaw-variance-series teoremini içerir, çünkü bağımsız merkezlenmiş terimlerin kısmi toplamları bir martingal oluşturur. Bölüm 11'deki geriye doğru martingaller güçlü yasanın üçüncü bir ispatını verir. P4, @prop:slaw-renewal içindeki hızın ötesinde yenileme teorisini ele alır ve yinelenmiş logaritma yasasını Brown hareketi yoluyla ispatlar.

## Başka kitaplar

Rick Durrett (2019) güçlü yasayı, üç seri teoremini, Kronecker lemmasını ve sayımlar için yenileme teoremini ispatlar [@durrett2019, Bölüm 2.4 ve 2.5]. Bölüm 2.5'te ayrıca @exr:slaw-marcinkiewicz alıştırmasındaki Marcinkiewicz ve Zygmund yasası da vardır. David Williams (1991) seri teoremlerini martingaller yoluyla verir [@williams1991, Bölüm 12]. Patrick Billingsley (1995) Kolmogorov eşitsizliklerini, üç seriyi ve yinelenmiş logaritma yasasını ele alır [@billingsley1995, Bölüm 9 ve 22] ve Bölüm 20'de Glivenko-Cantelli teoremini ispatlar.

## Lean

Mathlib'de güçlü yasa, `Mathlib.Probability.StrongLaw` içindeki `ProbabilityTheory.strong_law_ae` olarak yer alır. Bu, Banach uzayında değerler alan, ikişerli bağımsız, aynı dağılımlı ve integrallenebilir değişkenler için Etemadi biçimidir. `ProbabilityTheory.strong_law_ae_real` gerçek değerli durumdur. `ProbabilityTheory.strong_law_Lp`, $L^p$'de yakınsaklığı verir. @thm:slaw-maximal içindeki maksimal eşitsizlik, altmartingaller için `MeasureTheory.maximal_ineq` Doob eşitsizliğinin bir özel durumudur. Kronecker lemması, üç seri teoremi ve @thm:slaw-converse ile verilen karşıt sonuç Mathlib'de bulunamadı. @exr:slaw-lean alıştırması, güçlü yasayı $X_n$'den $X_n^2$'ye geçirmek için `iIndepFun.comp`, `iIndepFun.indepFun` ve `IdentDistrib.comp` kullanır.
