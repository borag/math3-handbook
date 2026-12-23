---
title: "Dereceli halka"
label: sec:rlr-graded
source: content/A7-commutative-algebra/11-regular-local-rings/05-rlr-graded.md
source_hash: "64d365bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 9, bir yerel halkaya $\operatorname{gr}_{\mathfrak{m}}(A) = \bigoplus_{i \ge 0} \mathfrak{m}^i/\mathfrak{m}^{i+1}$ dereceli halkasını bağladı. En düşük dereceli formu $f_s$ olan bir hiperyüzey için bu, teğet koninin halkası olan $k[x_1, \dots, x_n]/(f_s)$'dir (@lem:hsam-lowest-form). Kotanjant uzay onun derecesi $1$ olan parçasıdır. Düzenli bir yerel halka için bu parça ötekilerin hepsini belirler.

## Polinom halkaları ortaya çıkıyor

::: theorem thm:rlr-graded (Düzenli bir yerel halkanın dereceli halkası)
$(A, \mathfrak{m}, k)$, boyutu $d$ olan bir yerel Noether halkası olsun. O zaman $A$ ancak ve ancak, her $X_i$'nin derecesi $1$ olmak üzere, dereceli $k$-cebirleri olarak $\operatorname{gr}_{\mathfrak{m}}(A) \cong k[X_1, \dots, X_d]$ ise düzenlidir.

$A$ düzenli ise ve $x_1, \dots, x_d$, $\mathfrak{m}$'yi üretiyorsa $X_i$'yi $x_i$'nin $\mathfrak{m}/\mathfrak{m}^2$ içindeki sınıfına göndermek böyle bir izomorfizma verir.
:::

::: proof
$\operatorname{gr}_{\mathfrak{m}}(A) \cong k[X_1, \dots, X_d]$ ise derecesi $1$ olan parçaları karşılaştırın. Bunlar $\operatorname{edim} A = \dim_k \mathfrak{m}/\mathfrak{m}^2 = d$ verir, dolayısıyla $A$ düzenlidir.

Tersine, $\mathfrak{m} = (x_1, \dots, x_d)$ ve $S = k[X_1, \dots, X_d]$ olsun. $x_i$'lerin sınıfları $\operatorname{gr}_{\mathfrak{m}}(A)$'yı bir $k$-cebiri olarak üretir (@lem:hsam-associated-graded). Demek ki teoremdeki $\varphi : S \to \operatorname{gr}_{\mathfrak{m}}(A)$ dönüşümü örtendir ve dereceleri korur. Bir bağıntının $A$'yı boyutuna göre fazla küçük yapacağını gösteririz.

$d = 0$ için iki halka da $k$'dir. $d \ge 1$ olsun ve $\varphi$'nin birebir olmadığını varsayalım. Çekirdeği dereceli bir idealdir, dolayısıyla sıfırdan farklı bir $g$ formu içerir. $\varphi$, $k$ sabitleri üzerinde birim dönüşüm olduğundan bu formun $s$ derecesi en az $1$'dir. Çekirdek $gS$'yi içerir ve $g$ ile çarpma $S$ üzerinde birebirdir. $S$ içinde derecesi $i$ olan formların boyutu $\binom{i+d-1}{d-1}$'dir. Demek ki $i \ge s$ için
$$ \dim_k \mathfrak{m}^i/\mathfrak{m}^{i+1} \le \binom{i+d-1}{d-1} - \binom{i-s+d-1}{d-1} , $$
olur, $i < s$ için ise birinci terim bir sınırdır. @prop:hsam-hypersurface-lengths önermesindeki gibi, $i < n$ üzerinden toplayın. $n \ge s$ için
$$ \ell(A/\mathfrak{m}^n) \le \binom{n+d-1}{d} - \binom{n-s+d-1}{d} . $$ {#eq:rlr-too-small}
olur. İki binom katsayısı da $n$'nin, baş terimi $n^d/d!$ olan polinomlarıdır, dolayısıyla sağ taraf derecesi en çok $d - 1$ olan bir polinomdur. O hâlde $A$'nın Hilbert-Samuel polinomunun (Bölüm 9) $d(A)$ derecesi en çok $d - 1$'dir; bu, $d(A) = \dim A = d$ ile çelişir (@thm:hsam-dimension). Demek ki $\varphi$ bir izomorfizmadır.
:::

::: lean thm:rlr-graded
:::

İspat @thm:rlr-domain teoremini kullanmaz. Hatta o teoremin ikinci bir ispatına götürür, çünkü bir polinom halkasında bir çarpımın baş formu, çarpanların baş formlarının çarpımıdır (@exr:rlr-domain).

::: corollary cor:rlr-lengths (Düzenli bir yerel halkada uzunluklar)
$(A, \mathfrak{m}, k)$, boyutu $d$ olan düzenli bir yerel halka olsun. O zaman her $n \ge 1$ için $\ell(A/\mathfrak{m}^n) = \binom{n+d-1}{d}$ olur ve $A$'nın katlılığı $1$'dir.
:::

::: proof
$\mathfrak{m}^i/\mathfrak{m}^{i+1}$ katmanının boyutu, derecesi $i$ olan formların boyutu, yani $\binom{i+d-1}{d-1}$'dir. $i < n$ üzerinden toplamak, baş terimi $n^d/d!$ olan uzunluğu verir. $d = 0$ için uzunluk $1$'dir.
:::

::: lean cor:rlr-lengths
:::

Demek ki uzunluklar, halka ne olursa olsun, boyutu $d$ olan düzenli bir yerel halkayı boyutu $d$ olan afin uzay olarak görür. $\mathbb{Z}[x]_{(p, x)}$ ve $\mathbb{F}_p[x, y]_{(x, y)}$ için uzunluklar aynıdır. İkinci iddianın karşıtı geçersizdir. $k[x, y]/(x^2, xy)$'nin yerel halkasının katlılığı $1$'dir ve bu halka düzenli değildir.

## Düzenli bir noktanın teğet konisi

@thm:rlr-graded gereğince düzenli bir noktadaki teğet koni, boyutu $d$ olan doğrusal bir uzaydır. Orijinden geçen bir $f = 0$ hiperyüzeyi için bu, $f$'nin en düşük dereceli formunun doğrusal olduğunu ve teğet koninin, bu formun sıfır olduğu hiperdüzlem olduğunu söyler. @fig:rlr-graded düğümün iki noktasını gösterir.

::: figure fig:rlr-graded {fig=a7-rlr-graded width=0.92}
$y^2 = x^2 + x^3$ düğümünün iki noktası ve teğet konileri. Solda pürüzsüz $(-1, 0)$ noktası: en düşük dereceli form, $u = x + 1$ olmak üzere $-u$'dur ve koni tek bir doğrudur. Sağda orijin: en düşük dereceli form $y^2 - x^2$'dir ve koni iki doğrudur.
:::

$(-1, 0)$'da $u = x + 1$ koyun. O zaman $y^2 - x^2(1 + x) = y^2 - (u - 1)^2u$'nun en düşük dereceli formu $-u$'dur ve dereceli halka $k[u, y]/(u) \cong k[y]$'dir. Orijinde dereceli halka $k[x, y]/(y^2 - x^2)$'dir ve bu bir polinom halkası değildir.

::: check chk:rlr-graded
1. Boyutu $3$ olan düzenli bir yerel halkada $\mathfrak{m}^2/\mathfrak{m}^3$'ün boyutu nedir?
2. Hangi $c \in k$ için $y^2 = cx + x^3$'ün orijindeki dereceli halkası bir polinom halkasıdır?
3. Boyutu $1$ olan bir yerel halkada her $i \ge 1$ için $\dim_k \mathfrak{m}^i/\mathfrak{m}^{i+1} = 2$'dir. Bu halka düzenli midir?
:::
