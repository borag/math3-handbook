---
title: Yarı standart tablolar
source: content/D2-combinatorics/02-lgv/06-lgv-tableaux.md
source_hash: "870a8d5e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bölüntünün bir resmi vardır: @def:integer-partition içindeki Ferrers diyagramı. Hücrelerini satırlar boyunca zayıf biçimde, sütunlar boyunca kesin biçimde artan sayılarla doldurursanız bir tablo elde edersiniz. Bu dolgular, D6'daki simetrik fonksiyonlar teorisinin ana nesneleridir. Bu kısımda onları yollarla sayıyoruz.

## Tablolar

$\lambda = (\lambda_1, \dots, \lambda_k)$, $\lambda_1 \ge \dots \ge \lambda_k \ge 1$ olan bir bölüntü olsun. Bu bölüntünün [Young diyagramı]{.idx}nda her $i$ için $\lambda_i$ hücrelik bir satır vardır. Satırlar sola yaslanır ve 1. satır en üsttedir. Bu, D1'deki Ferrers diyagramıdır, yalnızca noktaların yerinde hücreler vardır. $(i, j)$ hücresi, $i$. satırdaki $j$. hücredir.

::: definition def:lgv-semistandard-tableau (Yarı standart tablo)
$\lambda$, $k$ parçalı bir bölüntü olsun ve $n \ge 1$ olsun. $\lambda$'nın Young diyagramının hücrelerinin $\{1, \dots, n\}$ içindeki sayılarla doldurulmasından oluşan bir $T$ dolgusuna, elemanları en çok $n$ olan $\lambda$ biçimli bir **yarı standart tablo** (semistandard tableau) denir. Sayılar her satır boyunca zayıf biçimde, her sütun boyunca kesin biçimde artar: $T(i, j) \le T(i, j + 1)$ ve $T(i, j) < T(i + 1, j)$.
:::

::: lean def:lgv-semistandard-tableau
:::

$(2, 1)$ biçimi ve $n = 2$ için iki tablo vardır: üstte $1\,1$, altta $2$ olan tablo ve üstte $1\,2$, altta $2$ olan tablo. Bir sütunun elemanları birbirinden farklıdır, bu yüzden uzunluğu $n$'den büyük olan bir sütun doldurulamaz. $k > n$ ise hiç tablo yoktur.

## Yollar olarak tablolar

Yollar satırlardan gelir. $T$'nin $i$. satırı, $A_i = (1 - i, 1)$ noktasından $B_i = (\lambda_i - i + 1, n)$ noktasına giden $L_i$ kafes yolunu verir. Bu yolun E adımları $T(i, 1), \dots, T(i, \lambda_i)$ yüksekliklerindedir. Bütün diğer adımları N adımıdır. @fig:lgv-tableau-paths içindeki resim, $(3, 2, 1)$ biçimli bir tablonun üç yolunu gösteriyor.

::: figure fig:lgv-tableau-paths {fig=d2-lgv-tableau-paths width=1.0}
Satırları $1\,1\,3$, $2\,3$ ve $4$ olan, elemanları en çok 4 olan $(3, 2, 1)$ biçimli tablo ve satırlara göre renklendirilmiş üç yolu. $i$. satırın yolunun E adımları, $i$. satırın elemanlarının yüksekliklerindedir.
:::

::: theorem thm:lgv-tableau-count (Determinant olarak tablolar) {lean="none: rests on LGV"}
$\lambda$, $k$ parçalı bir bölüntü olsun ve $n \ge 1$ olsun. Elemanları en çok $n$ olan $\lambda$ biçimli yarı standart tabloların sayısı şudur:
$$ \det \left( \binom{\lambda_j - j + i + n - 1}{n - 1} \right)_{i,j=1}^{k} , $$ {#eq:lgv-tableau-det}
burada $n - 1$'den küçük her $m$ tam sayısı için $\binom{m}{n - 1} = 0$ alınır.
:::

::: proof
$A_i$'den $B_j$'ye giden bir yolun $\lambda_j - j + i$ tane E adımı ve $n - 1$ tane N adımı vardır. Bu yüzden @eq:lgv-lattice-count gereğince @eq:lgv-tableau-det içindeki matris yol matrisidir ve $\lambda_j - j + i < 0$ olduğunda eleman 0'dır.

Elemanları $\{1, \dots, n\}$ içinde olan bir dolgunun zayıf biçimde artan her satırı, $A_i$'den $B_i$'ye giden bir yol verir ve böyle her yol tek bir satırdan gelir. Şimdi $i$ ve $i + 1$ numaralı satırları alın. $L_{i+1}$ yolu $(-i, 1)$ noktasından başlar, $L_i$ ise aynı yükseklikte, bir birim sağda başlar. $L_i$ yolunun $\lambda_i \ge \lambda_{i+1}$ tane E adımı vardır. Bu yüzden @lem:lgv-side-by-side, $L = L_{i+1}$ ve $L' = L_i$ ile uygulanır ve bu yollar ancak ve ancak $t = 1, \dots, \lambda_{i+1}$ için $T(i, t) < T(i + 1, t)$ ise kesişmez. Bu, sütunlar üzerindeki koşuldur. Bütün yollar 1'den $n$'ye kadar bütün yüksekliklere ulaşır. Bu nedenle her komşu çift kesişmiyorsa, her yükseklikte yollar sağdan sola $L_1, L_2, \dots, L_k$ sırasıyla durur ve hiçbir ikisi kesişmez. Böylece tablolar, $\sigma = \mathrm{id}$ olan kesişmeyen ailelere karşılık gelir.

$\lambda_i - i + 1 > \lambda_{i+1} - i$ olduğundan kaynaklar ve hedefler sağdan sola dizilir. Sıraları ters çevrilmiş $A_k, \dots, A_1$ ve $B_k, \dots, B_1$ listelerinin ikisi de güneydoğu sırasındadır. Bu yüzden @thm:lgv-noncrossing-count gereğince ailelerin sayısı, satırları ve sütunları ters sırada alınmış yol matrisinin determinantıdır. Satırların ve sütunların sırasını aynı permütasyonla ters çevirmek determinantı değiştirmez.
:::

Tek satır için, yani $k = 1$ için, formül $\binom{\lambda_1 + n - 1}{n - 1}$ verir. Bu, $n$ harfli bir alfabede uzunluğu $\lambda_1$ olan ve zayıf biçimde artan kelimelerin sayısıdır. $(3, 2, 1)$ biçimi ve $n = 4$ için determinant şudur:
$$ \det \begin{pmatrix} \binom{6}{3} & \binom{4}{3} & \binom{2}{3} \\ \binom{7}{3} & \binom{5}{3} & \binom{3}{3} \\ \binom{8}{3} & \binom{6}{3} & \binom{4}{3} \end{pmatrix} = \det \begin{pmatrix} 20 & 4 & 0 \\ 35 & 10 & 1 \\ 56 & 20 & 4 \end{pmatrix} = 64 . $$
`TestTableaux` testi, küçük biçimler için @eq:lgv-tableau-det ifadesini bütün dolguların sayımıyla karşılaştırır. @exr:lgv-shape-two-one ise $(2, 1)$ biçimi için $n(n^2 - 1)/3$ formülünü bulur.

## Bakış: Schur fonksiyonları

$x_1, \dots, x_n$ değişkenleri için, $h$ yüksekliğindeki E adımına $x_h$ ağırlığını verin. O zaman bir $T$ tablosunun ağırlığı $x^T = \prod_{\text{hücreler}} x_{T(i,j)}$ olur ve ağırlıklı yol matrisinin elemanları $h_{\lambda_j - j + i}(x_1, \dots, x_n)$ olur. Burada $h_m$, derecesi $m$ olan bütün tek terimlilerin toplamıdır, yani $m$ tane E adımı olan bütün yolların ağırlığıdır. O zaman @thm:lgv-lemma, Jacobi-Trudi özdeşliğini verir: $\lambda$ biçimli bütün tablolar üzerinden $x^T$ toplamı $\det(h_{\lambda_i - i + j})$ değerine eşittir. Bu toplam $s_\lambda$ Schur fonksiyonudur. D6'da Bölüm 1 ve 4 bu fonksiyonların teorisini kurar ve özdeşliğin bu ispatı Gessel ile Viennot'nun ispatıdır [@gessel1985].

::: check chk:lgv-tableaux
1. Elemanları en çok 3 olan $(2, 1)$ biçimli yarı standart tabloları listeleyin. $n = 3$ için $n(n^2 - 1)/3$ ile karşılaştırın.
2. Satırları $1\,2\,2$, $3\,3$ ve $4$ olan tablonun üç yolunu çizin ve kesişmediklerini kontrol edin.
:::
