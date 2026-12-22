---
title: Fonksiyon serileri
source: content/N6-measure/06-convergence-theorems/07-mct-series.md
source_hash: "19d06d88"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:mct-series, negatif olmayan fonksiyonlardan oluşan bir serinin, hiçbir koşul olmadan, terim terim integralini almayı sağlar. Terimleri iki işareti de alabilen bir seri için baskın yakınsaklık, aynı kuralı tek bir koşulla verir.

::: corollary cor:mct-series-signed
$g_1, g_2, \dots$ ölçülebilir olsun ve $\sum_k \int |g_k| \, d\mu < \infty$ olsun. O zaman $\sum_k g_k(x)$ serisi hemen her $x$ için mutlak yakınsar, toplamı integrallenebilirdir ve
$$ \int \sum_{k=1}^{\infty} g_k \, d\mu = \sum_{k=1}^{\infty} \int g_k \, d\mu . $$
:::

::: proof
$G = \sum_k |g_k|$ olsun. @prop:mct-series gereğince $\int G = \sum_k \int |g_k| < \infty$ olur, bu yüzden $G$ integrallenebilirdir ve hemen her yerde sonludur (@prop:lint-finite-ae). $G(x) < \infty$ olan yerlerde seri mutlak yakınsar. Kısmi toplamları $\sum_{k \le n} g_k$ için $G$ bir zarftır, bu yüzden @thm:mct-dominated limit ile integrali değiştirmemize izin verir.
:::

## İkinci sınıf öğrencisinin rüyası

$(a + b)^n = a^n + b^n$ olduğunu sanan bir öğrenci hata yapar. Aynı hataya benzeyen bir toplam ise gerçekte doğrudur:
$$ \int_0^1 x^{-x} \, dx = \sum_{n=1}^{\infty} n^{-n} = 1 + \frac14 + \frac1{27} + \frac1{256} + \cdots . $$
Buna ikinci sınıf öğrencisinin rüyası denir. @fig:mct-sophomore her iki tarafı gösteriyor.

::: figure fig:mct-sophomore {fig=n6-mct-sophomore width=0.95}
Solda: $x^{-x}$ fonksiyonunun $(0, 1]$ üzerindeki grafiği. $1$'den başlar, $x = \frac1e$ noktasında $e^{1/e} \approx 1.44$ olan maksimumuna ulaşır ve $1$'e döner. Altındaki alan $1.29129$'dur. Sağda: $\sum_n n^{-n}$ serisinin kısmi toplamları. Altı terimden sonra bu alandan farkları $2 \cdot 10^{-6}$'dan küçüktür.
:::

::: proposition prop:mct-sophomore
$$ \int_0^1 x^{-x} \, dx = \sum_{n=1}^{\infty} \frac{1}{n^n} \approx 1.2912859971 . $$ {#eq:mct-sophomore}
:::

::: proof
$(0, 1]$ üzerinde $x^{-x} = e^{-x \ln x}$ olur ve $-x \ln x \ge 0$ olur. Üstel seri şunu verir:
$$ x^{-x} = \sum_{k=0}^{\infty} \frac{(-x \ln x)^k}{k!} , $$
bu, negatif olmayan sürekli fonksiyonlardan oluşan bir seridir. Böylece @prop:mct-series şunu verir:
$$ \int_0^1 x^{-x} \, dx = \sum_{k=0}^{\infty} \frac{1}{k!} \int_0^1 (-x \ln x)^k \, dx . $$
$x = e^{-u}$ alın. Burada $u$, $\infty$'dan $0$'a gider ve $dx = -e^{-u} \, du$ olur. O zaman $-x \ln x = u e^{-u}$ olur. İntegraller negatif olmayan sürekli fonksiyonların has olmayan Riemann integralleridir, bu yüzden Lebesgue integralleriyle aynıdır (@thm:lint-improper). $v = (k + 1) u$ alıp gama fonksiyonunu kullanırsak şunu buluruz:
$$ \int_0^1 (-x \ln x)^k \, dx = \int_0^\infty u^k e^{-(k + 1) u} \, du = \frac{\Gamma(k + 1)}{(k + 1)^{k + 1}} = \frac{k!}{(k + 1)^{k + 1}} . $$
Böylece toplam $\sum_{k \ge 0} (k + 1)^{-(k + 1)} = \sum_{n \ge 1} n^{-n}$ olur.
:::

Seri hızlı yakınsar. $n > N$ için $n^{-n} \le (N + 1)^{-n}$ olur, bu yüzden $N$ teriminden sonraki kuyruk en çok bir geometrik toplamdır:
$$ \sum_{n > N} \frac{1}{n^n} \le \sum_{n > N} \frac{1}{(N + 1)^n} = \frac{1}{N (N + 1)^N} . $$ {#eq:mct-sophomore-tail}

::: algorithm alg:mct-sophomore (İkinci sınıf öğrencisinin rüyasının iki tarafı)
1. girdi: terim sayısı $N$ ve şerit sayısı $M$
2. $S = \sum_{n=1}^{N} n^{-n}$ ve $T = \frac{1}{N (N + 1)^N}$ olsun
3. $h = \frac1M$ ve $x_i = (i + \frac12) h$ orta noktalarıyla $Q = h \sum_{i=0}^{M - 1} x_i^{-x_i}$ olsun
4. $S$'yi, $\sum_n n^{-n} - S$ için $T$ sınırını ve orta nokta toplamı $Q$'yu döndürün
:::

$N = 1, \dots, 6$ için kısmi toplamlar $1$, $1.25$, $1.287037$, $1.290943$, $1.291263$ ve $1.291285$'tir. $N = 12$ için $T$ sınırı $10^{-14}$'ün altındadır. Orta nokta toplamları daha yavaştır: $M = 10, 100, 1000$ için hataları yaklaşık $2.0 \cdot 10^{-3}$, $2.9 \cdot 10^{-5}$ ve $3.8 \cdot 10^{-7}$'dir. $x^{-x}$ fonksiyonunun türevinin $0$'da logaritmik bir tekilliği vardır, bu yüzden $M$ her 10 katına çıktığında hata 100'de birine değil, yaklaşık 70'te birine iner. `limits` Go paketi bu adımları çalıştırır ve testleri iki tarafı da $1.2912859970626636$ ile karşılaştırır.

## Borel ve Cantelli'nin birinci lemması

Gösterge fonksiyonlarından oluşan bir serinin integralini almak, P1'deki bir sonucun (@thm:borel-cantelli-first) kısa bir ispatını verir. $A_1, A_2, \dots$ kümeleri için $\limsup_n A_n$ kümesi, sonsuz sayıda $A_n$ içinde bulunan noktaların kümesidir.

::: proposition prop:mct-borel-cantelli
$A_1, A_2, \dots \in \mathcal{A}$ olsun ve $\sum_n \mu(A_n) < \infty$ olsun. O zaman $\mu(\limsup_n A_n) = 0$ olur: hemen her nokta yalnızca sonlu sayıda $A_n$ içindedir.
:::

::: proof
$C = \sum_n \mathbf{1}_{A_n}$ olsun. O zaman $C(x)$, $x$'i içeren $A_n$ kümelerini sayar ve $\limsup_n A_n = \{C = \infty\}$ olur. @prop:mct-series gereğince $\int C \, d\mu = \sum_n \mu(A_n) < \infty$ olur. Bu yüzden @prop:lint-finite-ae gereğince $C$ hemen her yerde sonludur.
:::

İspat, P1'in verdiğinden fazlasını verir: sayımın integrali olan $\int C \, d\mu$, $\sum_n \mu(A_n)$'dir. Bir olasılık için bu, bir noktayı içeren kümelerin ortalama sayısıdır. @fig:mct-borel-cantelli, $[0, 1)$ çemberi çevresinde uç uca dizilmiş iki yay dizisi için bu sayımı gösteriyor.

::: figure fig:mct-borel-cantelli {fig=n6-mct-borel-cantelli width=0.95}
$[0, 1)$ çevresinde uç uca dizilmiş $A_n$ yayları için, ilki $0$'dan başlayarak, $K = 5, 20, 60$ değerlerinde $C_K(x) = \sum_{n \le K} \mathbf{1}_{A_n}(x)$ sayımı. Solda: uzunlukları $\frac{1}{n^2}$ olan yaylar. Toplam uzunlukları $\frac{\pi^2}{6} \approx 1.64$'tür, bu yüzden bir kez dolanıp dururlar ve her $K$ için $C_K \le 2$ olur. Sağda: uzunlukları $\frac1n$ olan yaylar. Toplam uzunlukları sonsuzdur, bu yüzden tekrar tekrar dolanırlar ve $C_K$ her noktada $\ln K$ gibi büyür.
:::

::: check chk:mct-series
1. @cor:mct-series-signed ile $\int_0^1 \sum_{k \ge 1} \frac{(-1)^k x^k}{k^2} \, dx$ integralini bir seri olarak bulun.
2. @eq:mct-sophomore-tail sınırı, hatanın $10^{-9}$'un altında olması için $\sum n^{-n}$ serisinin kaç terimini ister?
3. $[0, 1]$ içinde $A_n = [0, \frac1n]$ olsun. $\sum_n m(A_n)$ sonlu mudur? $\limsup_n A_n$ kümesini ve ölçüsünü bulun.
:::
