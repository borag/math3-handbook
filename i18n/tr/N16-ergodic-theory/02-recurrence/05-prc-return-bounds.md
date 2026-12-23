---
title: "Bir küme kendisiyle ne kadar erken kesişir"
source: content/N16-ergodic-theory/02-recurrence/05-prc-return-bounds.md
source_hash: "59eabe98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A$'nın ilk noktaları ne zaman geri gelir? $\mu(A \cap T^{-n}A) > 0$ olan $n$ sayılarına bakarız: böyle bir anda $A$'nın ölçüsü pozitif olan bir parçası yeniden $A$'dadır. $(X, \mathcal{B}, \mu, T)$ bir sistem ve $\mu(A) > 0$ olsun.

::: proposition prop:prc-soon (Erken bir dönüş)
$1 \le n \le \frac{1}{\mu(A)}$ ve $\mu(A \cap T^{-n}A) > 0$ olan bir $n$ vardır.
:::

::: proof
$N = \lfloor 1/\mu(A) \rfloor$ olsun. $N + 1$ tane olan $A, T^{-1}A, \dots, T^{-N}A$ kümelerinin toplam ölçüsü $(N + 1)\mu(A) > 1$'dir. Demek ki bunlardan ikisi, diyelim $i < j$ olmak üzere $T^{-i}A$ ve $T^{-j}A$, ölçüsü pozitif olan bir kümede kesişir. Bu küme $T^{-i}(A \cap T^{-(j-i)}A)$'dır, dolayısıyla ölçüsü $A \cap T^{-(j-i)}A$'nınkine eşittir ve $1 \le j - i \le N$'dir.
:::

Yalnızca $\mu(A)$'ya bağlı olan daha iyi bir sınır yoktur (@exr:prc-soon-sharp). $A = [0, 0.1)$ için sınır $10$'dur ve altın dönmenin ilk dönüşü $5$ anındadır.

$R_A = \{ n \ge 1 : \mu(A \cap T^{-n}A) > 0 \}$ kümesi @thm:prc-poincare gereğince sonsuzdur. Boşlukları da sınırlıdır.

::: definition def:prc-syndetic (Sindetik küme)
Bir $S$ pozitif tam sayılar kümesi için, ardışık $L$ pozitif tam sayıdan oluşan her blok $S$'nin bir elemanını içerecek biçimde bir $L$ varsa $S$'ye bir **sindetik küme** (syndetic set) denir.
:::

$7$'nin katları bir sindetik kümedir, kareler ise değildir.

::: theorem thm:prc-difference (Bir kümenin dönüş zamanları sindetiktir)
$(X, \mathcal{B}, \mu, T)$ bir sistem ve $\mu(A) > 0$ olsun. O zaman $\mu(A \cap T^{-n}A) > 0$ olan $n \ge 1$ sayılarının $R_A$ kümesi sindetiktir.
:::

::: proof
$T^{-n_i}A$ kümelerinin herhangi ikisinin yalnızca sıfır ölçülü kümelerde kesiştiği $0 = n_1 < n_2 < \dots < n_k$ ailelerine bakın. O zaman $k \mu(A) \le 1$'dir, dolayısıyla $k$'si en büyük olan bir aile alabiliriz. $m \ge 1$ ve $n = m + n_k$ olsun. $n > n_k$ olduğundan, $n$ eklenmiş aile artık izin verilen bir aile değildir. Demek ki $T^{-n}A$, bir $T^{-n_i}A$ ile pozitif ölçüde kesişir ve yukarıdaki gibi $n - n_i \in R_A$'dır. Bu sayı $m$ ile $m + n_k$ arasındadır. Bu yüzden $L = n_k + 1$ her blok için işe yarar.
:::

Altın dönme ve $A = [0, 0.1)$ için $R_A$ kümesi, $n\alpha$'nın bir tam sayıya $0.1$'den yakın olduğu $n$'lerden oluşur: $5, 8, 13, 21, 26, 29, 34, 42, 47, 50, 55, \dots$ Buradaki boşluklar $3$, $5$ ve $8$'dir. $L$ sayısı yalnızca $\mu(A)$'ya değil, $T$'ye de bağlıdır: küçük bir açı kadar dönme için büyüktür.

Bölüm 3'teki Khinchin teoremi, sindetik bir an kümesi için $\mu(A \cap T^{-n}A) > \mu(A)^2 - \varepsilon$ olduğunu söyler. Bölüm 11, $A \cap T^{-n}A \cap \dots \cap T^{-kn}A$'yı inceler. Sonraki kısım bunu bir ölçü olmadan yapar.

::: check chk:prc-return-bounds
1. Onluk tabandaki basamaklarının sayısı çift sayı olan $n \ge 1$ tam sayılarının kümesi sindetik midir?
2. İkiye katlama dönüşümü ve $A = [0, \frac12)$ için, ayrıca $A = [0, \frac14) \cup [\frac12, \frac34)$ ve $\frac14$ kadar dönme için $R_A$'yı bulun.
:::
