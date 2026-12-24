---
title: Tensör rankı ve hızlı matris çarpımı
source: content/A2-advanced-linear-algebra/11-tensor-products/07-tp-rank.md
source_hash: "835fd1b8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okul yöntemi, iki $n \times n$ matrisi $n^3$ çarpma ve $n^3 - n^2$ toplama ile çarpar. 1969'da Strassen, iki $2 \times 2$ matrisi sekiz yerine yedi çarpma ile çarpmanın bir yolunu buldu ve bunu kullanarak $n \times n$ matrisleri yaklaşık $n^{2.81}$ işlemle çarptı [@strassen1969]. Bu kısım, onun keşfinin üç çarpanlı bir tensörün rankı hakkında bir ifade olduğunu ve böyle bir ranka ilişkin her sınırın matris çarpımının maliyeti için bir sınır verdiğini gösterir.

## Tensör olarak çift doğrusal dönüşümler

$U$, $V$ ve $W$ sonlu boyutlu olsun. Bir $\beta : U \times V \to W$ çift doğrusal dönüşümü, @thm:tp-universal gereğince, $\beta(a, b) = L(a \otimes b)$ olacak biçimde bir $L : U \otimes V \to W$ doğrusal dönüşümüdür. @thm:tp-hom teoremi ve @thm:tp-isomorphisms teoremindeki kurallar gereğince, $U \otimes V \to W$ doğrusal dönüşümleri şu uzayın elemanlarıdır:
$$ (U \otimes V)^{*} \otimes W \cong U^{*} \otimes V^{*} \otimes W, $$ {#eq:tp-bilinear-tensor}
ve $u \in U^{*}$, $v \in V^{*}$, $w \in W$ için $u \otimes v \otimes w$ saf tensörü, $(a, b) \mapsto u(a)\,v(b)\,w$ çift doğrusal dönüşümüdür. Dolayısıyla $\beta$'nın tensörünü $r$ saf tensörün toplamı olarak yazmak, şunu yazmakla aynıdır:
$$ \beta(a, b) = \sum_{k=1}^{r} u_k(a)\, v_k(b)\, w_k \qquad \text{şu değerlerin her biri için: } a \in U,\ b \in V. $$ {#eq:tp-bilinear-algorithm}
Bir program olarak okunduğunda @eq:tp-bilinear-algorithm, $a$'nın $r$ tane doğrusal formunu ve $b$'nin $r$ tane doğrusal formunu hesaplar, bunları ikişer ikişer çarpar ve $r$ çarpımın doğrusal bileşimlerini döndürür. Formlar ve bileşimler yalnızca toplama ve sabitlerle çarpma ister. Bu yüzden $\beta$'nın tensörünün rankı, bu biçimdeki bir programın gerektirdiği en az çarpım sayısıdır.

En önemli dönüşüm matris çarpımıdır. $m \times n$ boyutlu $A$ ve $n \times p$ boyutlu $B$ matrisleri için, $E_{ij}$ matris birimleri ve $E^{*}_{ij}$ dual taban olsun; böylece $E^{*}_{ij}(A) = a_{ij}$ olur. $(AB)_{il} = \sum_j a_{ij} b_{jl}$ olduğundan, $(A, B) \mapsto AB$ dönüşümünün tensörü şudur:
$$ \langle m, n, p \rangle = \sum_{i=1}^{m} \sum_{j=1}^{n} \sum_{l=1}^{p} E^{*}_{ij} \otimes E^{*}_{jl} \otimes E_{il}, $$ {#eq:tp-matmul-tensor}
yani $mnp$ saf tensörün toplamı. Bu, okul yöntemidir ve $\langle m, n, p \rangle$ tensörünün rankının en çok $mnp$ olduğunu gösterir. $2 \times 2$ matrisler için bu sayı 8'dir.

## Strassen'in yedi çarpımı

::: proposition prop:tp-strassen (Strassen özdeşliği)
$A$ ve $B$, elemanları $A_{ij}$, $B_{ij}$ bir halkada olan $2 \times 2$ matrisler olsun; halkanın değişmeli olması gerekmez. Şu yedi çarpımı oluşturun:
$$ \begin{aligned} M_1 &= (A_{11} + A_{22})(B_{11} + B_{22}), & M_2 &= (A_{21} + A_{22}) B_{11}, & M_3 &= A_{11}(B_{12} - B_{22}), \\ M_4 &= A_{22}(B_{21} - B_{11}), & M_5 &= (A_{11} + A_{12}) B_{22}, & M_6 &= (A_{21} - A_{11})(B_{11} + B_{12}), \\ M_7 &= (A_{12} - A_{22})(B_{21} + B_{22}). \end{aligned} $$ {#eq:tp-strassen-products}
O zaman $C = AB$ matrisinin elemanları şunlardır:
$$ C_{11} = M_1 + M_4 - M_5 + M_7, \quad C_{12} = M_3 + M_5, \quad C_{21} = M_2 + M_4, \quad C_{22} = M_1 - M_2 + M_3 + M_6. $$ {#eq:tp-strassen-sums}
Dolayısıyla $\langle 2, 2, 2 \rangle$ tensörünün rankı en çok 7'dir.
:::

::: proof
Her çarpımı açın ve her terimde $A$'nın elemanını solda tutun. $C_{12}$ için $M_3 + M_5 = A_{11}B_{12} - A_{11}B_{22} + A_{11}B_{22} + A_{12}B_{22} = A_{11}B_{12} + A_{12}B_{22}$ olur; @exr:tp-strassen-expand alıştırması öteki üç elemanı aynı biçimde hesaplıyor. Hiçbir adım iki çarpanın sırasını değiştirmez, bu yüzden ispat her halkada geçerlidir. Her $M_k$, $u_k$ ve $v_k$ doğrusal formları için $u_k(A)\,v_k(B)$'dir ve @eq:tp-strassen-sums, elemanları $0$ ve $\pm 1$ olan sabit $W_k$ matrisleri için $AB = \sum_{k=1}^{7} u_k(A)\, v_k(B)\, W_k$ yazar. Bu, $r = 7$ için @eq:tp-bilinear-algorithm eşitliğidir.
:::

::: lean prop:tp-strassen
:::

@fig:tp-strassen-products içindeki resim yedi $u_k \otimes v_k \otimes W_k$ saf tensörünü çiziyor. Resmin betiği, bunların toplamının $m = n = p = 2$ için @eq:tp-matmul-tensor tensörü olduğunu kontrol eder; bu, @prop:tp-strassen önermesinin ikinci bir ispatıdır.

::: figure fig:tp-strassen-products {fig=a2-tp-strassen-products width=1}
Strassen'in yedi çarpımı. $k$ satırı, $A$'nın, $B$'nin ve $C$'nin blokları için üç $2 \times 2$ ızgara gösterir. İlk iki ızgarada $+$ ya da $-$ ile işaretli bir hücre, $M_k$'nin çarpanına o işaretle girer. Üçüncü ızgarada işaretli bir hücre, $+M_k$ ya da $-M_k$ alan bir $C$ elemanıdır. Her satır bir $u_k \otimes v_k \otimes W_k$ saf tensörüdür ve yedi satırın toplamı, çarpımın $\langle 2, 2, 2 \rangle$ tensörünü verir.
:::

@prop:tp-strassen önermesindeki halka bir matrisler halkası olabilir. Bu yüzden $n$ çift ise $A$ ve $B$'yi $n/2$ boyutunda dört bloğa bölebilir, yedi blok çarpımını aynı yöntemle hesaplayabilir ve $C$'yi @eq:tp-strassen-sums ile oluşturabilirsiniz. A1'in blok çarpım kuralı (@prop:block-product), sonucun $AB$ olduğunu söyler.

::: algorithm alg:tp-strassen (Strassen çarpımı)
1. $A$ ve $B$, $n \times n$ boyutlu olsun ve $c$ bir kesme boyutu olsun
2. $n \le c$ ise okul yöntemiyle $AB$'yi döndürün
3. $n$ tek sayı ise $A$'ya ve $B$'ye bir sıfır satırı ve bir sıfır sütunu ekleyin, bu algoritmayı uygulayın ve sonucun son satırını ve sütununu silin
4. $A$ ve $B$'yi $n/2$ boyutunda dört bloğa bölün
5. @eq:tp-strassen-products eşitliklerindeki $M_1, \dots, M_7$ çarpımlarını, her birini bu algoritmayla hesaplayın
6. $C$'nin dört bloğunu @eq:tp-strassen-sums ile oluşturun ve $C$'yi döndürün
:::

`examples/A2/strassen/strassen.go` içindeki Go fonksiyonu `Strassen` bu adımları izler.

$n = 2^k$ ve $c = 1$ kesme boyutu için işlemleri sayın. $T(n)$, sayılar üzerindeki toplama, çıkarma ve çarpmaların sayısı olsun. 5. adım 10, 6. adım 8 blok toplamı yapar ve her biri $(n/2)^2$ elemanlıdır, dolayısıyla
$$ T(1) = 1, \qquad T(n) = 7\,T(n/2) + 18 \left(\frac{n}{2}\right)^{2}. $$
Çözüm $T(n) = 7 n^{\log_2 7} - 6 n^2$'dir. $\log_2 7 \approx 2.807$ olduğundan bu $O(n^{2.81})$'dir; okul yöntemi için ise $2n^3 - n^2$ vardır. Fazladan toplamalar yüzünden Strassen'in sayısı yalnızca $n = 1024$'ten başlayarak daha küçüktür. Bu yüzden daha iyi bir plan, bir kesme boyutunda durmaktır. Altında okul yöntemi olan Strassen yönteminin bir adımı $7\bigl(2(n/2)^3 - (n/2)^2\bigr) + 18(n/2)^2 = \tfrac74 n^3 + \tfrac{11}{4} n^2$ işlem alır; bu sayı $n > 15$ olur olmaz $2n^3 - n^2$'den küçüktür.

İşlem sayısı süre değildir. @fig:tp-strassen-speed içindeki resim, iki Go fonksiyonunun tek çekirdekteki sürelerini, kesme boyutu 64 ile gösterir. Strassen çarpımı $n = 1536$'dan itibaren daha hızlıdır ve $n = 2048$'de 1.51 kat hızlıdır; çarpma sayısı ise $(8/7)^5 \approx 1.95$ öngörür. `Strassen` içindeki her blok toplamı yeni bir matris ayırır ve yöntemi kullanan kütüphaneler toplamaları yerinde yapar.

::: figure fig:tp-strassen-speed {fig=a2-tp-strassen-speed width=1}
`examples/A2/strassen` testlerinden, Go 1.26 ile bir AMD EPYC sunucusunun tek çekirdeğinde okul çarpımı `Plain` ve kesme boyutu 64 olan `Strassen` süreleri. (a) İki sürenin saniye cinsinden $n$'ye göre grafiği, ikisi de logaritmik ölçekte. (b) `Plain` süresinin `Strassen` süresine oranı: Strassen çarpımı 1 çizgisinin üstünde daha hızlıdır ve bu çizgiyi $n = 1024$ ile $n = 1536$ arasında geçer.
:::

## Matris çarpımının üssü

::: definition def:tp-omega (Matris çarpımının üssü) {lean="none: the definition counts the arithmetic operations of an algorithm, and Mathlib has no model of algebraic algorithms and their cost"}
Bir $F$ cismi üzerinde **matris çarpımının üssü** (exponent of matrix multiplication), $F$ üzerindeki iki $n \times n$ matrisin $F$'de $O(n^{\tau})$ toplama, çıkarma ve çarpma ile çarpılabildiği bütün $\tau$ sayılarının infimumu olan $\omega$ sayısıdır.
:::

Çarpımın $n^2$ elemanı vardır ve her biri en az bir işlem ister, dolayısıyla $2 \le \omega \le 3$ olur. Strassen algoritması $\omega \le \log_2 7$ verir. Aynı ispat her çift doğrusal algoritma için işler.

::: theorem thm:tp-rank-omega (Rank üssü sınırlar) {lean="none: the statement uses the exponent of matrix multiplication, which needs a model of algorithms and their cost that Mathlib does not have"}
$\langle m, m, m \rangle$ tensörünün rankı en çok $r$ ise $\omega \le \log_m r$ olur.
:::

::: proof
$m \times m$ matrisler için @eq:tp-bilinear-algorithm eşitliğindeki gibi $AB = \sum_{k=1}^{r} u_k(A)\, v_k(B)\, W_k$ yazın ve $s$, bu formülün $r$ çarpımın yanında kullandığı toplama ve sabitle çarpma sayısı olsun. $B = I$ için $W_k$ matrisleri bütün $m \times m$ matrisleri gerer, dolayısıyla $r \ge m^2$ olur. Her çarpım $A$'dan gelen çarpanı solda tutar, bu yüzden formül elemanlar blok olduğunda da geçerlidir. $n = m^k$ için matrisleri $m^{k-1}$ boyutunda $m^2$ bloğa bölün ve formülü özyinelemeli uygulayın. Maliyet $C(0) = 1$ eşitliğini ve şu eşitsizliği sağlar:
$$ C(k) \le r\, C(k-1) + s\, m^{2(k-1)}. $$
$r \ge m^2$ olduğundan bu, $C(k) \le (1 + sk)\, r^k = (1 + s \log_m n)\, n^{\log_m r}$ verir. Diğer $n$ boyutları sıfırlarla doldurulur, dolayısıyla her $\varepsilon > 0$ için $\tau = \log_m r$ ile maliyet $O(n^{\tau + \varepsilon})$ olur.
:::

Bu, bütün $n$ boyutları hakkındaki bir soruyu, sabit tensörlerin rankı hakkındaki bir soruya çevirir. $\langle 2, 2, 2 \rangle$ tensörünün rankı tam olarak 7'dir [@winograd1971]. $\langle 3, 3, 3 \rangle$ tensörünün rankı bilinmiyor ve 21 ya da daha küçük bir rank $\log_2 7$ sınırını geçerdi.

1979'dan sonraki $\omega$ sınırları, @eq:tp-w-tensor eşitliğindeki $t$ tensörü gibi, küçük ranklı tensörlerin limiti olan tensörleri kullanır. @fig:tp-omega-bounds içindeki resim rekoru yıllara göre gösterir. Coppersmith ve Winograd'ın 1990 tarihli $\omega < 2.3755$ sınırı yirmi yıl geçerli kaldı. Aralık 2026 itibarıyla yayımlanmış en iyi sınır, 2025 tarihli $\omega < 2.371339$ sınırıdır [@almanduan2025]. Aynı yöntemle 2026 tarihli ön baskılar yalnızca sonraki basamakları düşürür, örneğin $2.371177$'ye [@dupont2026]. $\omega = 2$ olduğu bir sanıdır. OpenAI'ın iki ön baskısı başka savlar öne sürüyor: 2 Ekim 2026 tarihli olanı $\mathbb{C}$ üzerinde $\omega \le \frac94$ [@openai2026t], 24 Kasım 2026 tarihli olanı her cisim üzerinde $\omega = \frac94$ [@openai2026u]. İkinci sav doğruysa sanı yanlıştır. Bu satırlar yazılırken bu ön baskılar hakem değerlendirmesinden geçmemiştir ve bu bölüm onları kullanmaz.

::: figure fig:tp-omega-bounds {fig=a2-tp-omega-bounds width=0.85}
$\omega$ için üst sınırlar, yayın yılına göre; 1969'da Strassen'in $\log_2 7 \approx 2.807$ değerinden 2025'teki $2.371339$ değerine kadar. Her nokta yayımlanmış bir sınırdır ve basamaklı çizgi her yıl, o yıla kadarki bu sınırların en iyisidir. 2'deki alt kenar alt sınırdır ve 3'teki kesikli çizgi okul yöntemidir. Makalelerin listesi, şeklin betiğinin yanındaki veri dosyasındadır.
:::

Bu sınırların içinde gizlenen sabitler o kadar büyüktür ki yöntemler yalnızca herhangi bir bilgisayarın tutabileceğinden çok daha büyük matrislerde kazanç sağlardı. Strassen yöntemi bir istisnadır ve doğruluk bakımından bir bedeli vardır. Yuvarlama hataları yalnızca $\|A\|\,\|B\|$ cinsinden sınırlıdır, bu yüzden $AB$'nin küçük bir elemanı bütün basamaklarını kaybedebilir [@higham2002, Bölüm 23]. Bölüm 14 kayan noktalı sayıların hatalarına geri döner.

::: check chk:tp-rank
1. $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ ve $B = \begin{bmatrix} 5 & 6 \\ 7 & 8 \end{bmatrix}$ için $AB$'yi @prop:tp-strassen önermesindeki yedi çarpımla hesaplayın.
2. $3 \times 3$ matrisleri 23 çarpma ile çarpan bir algoritma $\omega$ için hangi üst sınırı verirdi? Bu sınır $\log_2 7$'den daha iyi mi?
3. @thm:tp-rank-omega teoreminin ispatında matris elemanlarının değişmeli olmamasına neden izin verilmesi gerekir?
:::
