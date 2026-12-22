---
title: Alıştırmalar
source: content/A4-rings/07-chinese-remainder-rings/exercises.md
source_hash: "9f5eb349"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rcrt-system {level=1}
1. @alg:rcrt-integers algoritmasını kullanarak $x \equiv 1 \pmod 4$, $x \equiv 2 \pmod 9$ ve $x \equiv 3 \pmod 5$ sistemini çözün. $e_1$, $e_2$, $e_3$ elemanlarını ve $0$ ile $179$ arasındaki çözümü verin.
2. $x \equiv 3 \pmod 4$, $x \equiv 5 \pmod 6$ sisteminin modülleri aralarında asal değildir. Sistemin çözümleri olduğunu gösterin ve hepsini bulun.
3. $x \equiv 1 \pmod 4$, $x \equiv 2 \pmod 6$ sisteminin çözümü olmadığını gösterin.
:::

::: exercise exr:rcrt-idempotents-z12 {level=1}
1. On iki sınıfın karesini alarak $\mathbb{Z}/12$ halkasının bütün idempotent elemanlarını bulun.
2. Listenizi @prop:rcrt-idempotents-zn önermesiyle karşılaştırın.
3. $e = 4$ alın. $4 \cdot \mathbb{Z}/12$ ve $9 \cdot \mathbb{Z}/12$ halkalarını, bu halkaların birim elemanlarını ve hangi $\mathbb{Z}/n$ halkalarına izomorf olduklarını bulun.
:::

::: exercise exr:rcrt-three-values {level=1}
1. Lagrange tabanıyla, $\mathbb{Q}[x]$ içinde derecesi en çok $2$ olan ve $f(-1) = 2$, $f(1) = 0$, $f(2) = 5$ koşullarını sağlayan $f$ polinomunu bulun.
2. $\mathbb{F}_7[x]$ içinde derecesi en çok $2$ olan ve $f(0) = 1$, $f(1) = 2$, $f(2) = 4$ koşullarını sağlayan $f$ polinomunu bulun.
:::

::: exercise exr:rcrt-x-and-x-minus-1 {level=2}
1. $\mathbb{Z}[x]$ içindeki $(x)$ ve $(x - 1)$ ideallerinin aralarında asal olduğunu ve çarpımlarının $(x^2 - x)$ olduğunu gösterin.
2. $f \mapsto (f(0), f(1))$ dönüşümüyle $\mathbb{Z}[x]/(x^2 - x) \cong \mathbb{Z} \times \mathbb{Z}$ olduğunu gösterin.
3. @thm:rcrt-crt ispatındaki $e_1$ ve $e_2$ elemanlarını bulun ve sınıflarının idempotent olduğunu kontrol edin.
4. Aynı dönüşümle $\mathbb{Z}[x]/(x^2 - 2x)$ halkasının $\mathbb{Z} \times \mathbb{Z}$ halkasına izomorf olmadığını gösterin. $(f(0), f(2))$ değer çifti olmayan bir tam sayı çifti bulun.
:::

::: exercise exr:rcrt-product-intersection {level=2}
1. Değişmeli bir halkanın her $I$ ve $J$ ideali için $(I \cap J)(I + J) \subseteq IJ$ olduğunu gösterin.
2. İki ideal için @prop:rcrt-product-inter sonucunu çıkarın.
3. $\mathbb{Q}[x, y]$ içindeki $I = (x)$ ve $J = (x, y)$ idealleri için $IJ$ ve $I \cap J$ kümelerini bulun ve farklı olduklarını gösterin.
:::

::: exercise exr:rcrt-gaussian-5 {level=2}
1. @prop:ufd-gaussian-mod-p sonucunu ve $\mathbb{F}_5$ üzerindeki $x^2 + 1 = (x - 2)(x + 2)$ çarpanlamasını kullanarak $\mathbb{Z}[i]/(5) \cong \mathbb{F}_5 \times \mathbb{F}_5$ olduğunu gösterin.
2. $\mathbb{Z}[i]/(5)$ halkasının $0$ ve $1$ dışındaki iki idempotent elemanını, $0 \leq a, b \leq 4$ olmak üzere $a + bi$ biçiminde bulun ve idempotent olduklarını kontrol edin.
3. $\mathbb{Z}[i]/(3)$ halkasının bir cisim olduğunu, dolayısıyla sıfırdan farklı iki halkanın çarpımı olmadığını gösterin.
:::

::: exercise exr:rcrt-hermite-one {level=2}
1. $\mathbb{Q}[x]$ içinde derecesi en çok $2$ olan ve $f(1) = 2$, $f'(1) = -1$, $f''(1) = 4$ koşullarını sağlayan $f$ polinomunu bulun. Onu $x - 1$ kuvvetleriyle yazın.
2. $(x^2)$ ve $(x - 1)$ ideallerini kullanarak derecesi en çok $2$ olan ve $f(0) = 1$, $f'(0) = 0$, $f(1) = 0$ koşullarını sağlayan $f$ polinomunu bulun.
3. 1\. maddenin neden @cor:rcrt-hermite sonucunun $k = 1$ durumu olduğunu ve neden Taylor formülü olduğunu açıklayın.
:::

::: exercise exr:rcrt-roots-105 {level=2}
1. $3$, $5$ ve $7$ modülleri için @alg:rcrt-integers algoritmasındaki $e_1$, $e_2$, $e_3$ elemanlarını bulun.
2. $\mathbb{Z}/105$ içindeki $1$'in sekiz karekökünü $\pm e_1 \pm e_2 \pm e_3$ toplamları olarak bulun.
3. $u \neq \pm 1$ olan her karekök için $\gcd(u - 1, 105)$ değerini hesaplayın.
:::

::: exercise exr:rcrt-crt-induction {level=3}
@thm:rcrt-crt teoremini $k$ ideal için, $k = 2$ durumundan başlayarak $k$ üzerinden tümevarımla ispatlayın.

1. $k = 2$ durumunu @eq:rcrt-one içindeki $a$ ve $b$ elemanlarıyla ispatlayın.
2. $k \geq 3$ için $J = I_1 \cdots I_{k-1}$ olsun. $J$ ile $I_k$ ideallerinin aralarında asal olduğunu ve $R/JI_k \cong R/J \times R/I_k$ olduğunu gösterin.
3. Tümevarımı tamamlayın ve elde ettiğiniz izomorfizmanın @eq:rcrt-map dönüşümü olduğunu kontrol edin.
:::

::: exercise exr:rcrt-split-direct {level=3}
$e$, değişmeli bir $R$ halkasının idempotent elemanı olsun. @prop:rcrt-idempotent-split önermesini @thm:rcrt-crt teoremini kullanmadan ispatlayın.

1. $Re = \{re : r \in R\}$ kümesinin $R$ halkasının toplaması ve çarpması altında kapalı olduğunu ve birim elemanı $e$ olan bir halka olduğunu gösterin.
2. $R \to Re \times R(1 - e)$, $r \mapsto (re, r(1 - e))$ dönüşümünün bir halka izomorfizması olduğunu gösterin.
3. Bir tamlık bölgesinin $0$ ve $1$ dışında idempotent elemanı olmadığını, dolayısıyla bir tamlık bölgesinin sıfırdan farklı iki halkanın çarpımı olmadığını gösterin.
4. $e$ ve $f$ idempotent elemanlar olsun ve $ef = 0$ olsun. $e + f$ elemanının idempotent olduğunu gösterin.
:::

::: exercise exr:rcrt-x4-minus-1 {level=3}
$x^4 - 1$ polinomunun çarpanlara ayrılışını ve @thm:rcrt-crt teoremini kullanarak her halkayı cisimlerin çarpımı olarak yazın.

1. $\mathbb{C}[x]/(x^4 - 1)$.
2. $\mathbb{R}[x]/(x^4 - 1)$; bunun için $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$ izomorfizmasını kullanın.
3. $\mathbb{F}_5[x]/(x^4 - 1)$ ve $\mathbb{F}_3[x]/(x^4 - 1)$.

Her durumda idempotent elemanları sayın.
:::

::: exercise exr:rcrt-needs-coprime {level=3}
$I$ ve $J$, değişmeli bir $R$ halkasının idealleri olsun.

1. $R/(I \cap J) \to R/I \times R/J$ dönüşümünün ancak ve ancak $I + J = R$ ise örten olduğunu gösterin. İpucu: $r$ elemanı $(1, 0)$ çiftine gidiyorsa $1 - r$ ve $r$ elemanlarına bakın.
2. $\mathbb{Z}/mn \to \mathbb{Z}/m \times \mathbb{Z}/n$ dönüşümünün ancak ve ancak $\gcd(m, n) = 1$ ise bir izomorfizma olduğunu gösterin.
3. $\mathbb{Z}[x]$ içinde $I = (2)$ ve $J = (x)$ olsun. $(1, 0)$ çiftinin $\mathbb{Z}[x] \to \mathbb{Z}[x]/I \times \mathbb{Z}[x]/J$ dönüşümünün görüntüsünde olmadığını gösterin.
:::

::: exercise exr:rcrt-sunzi {level=4 source=oconnor2003sz}
Sunzi Suanjing, üçer üçer sayıldığında $2$, beşer beşer sayıldığında $3$, yedişer yedişer sayıldığında $2$ kalan bir sayıyı sorar. Kuralı, üç kalanı $70$, $21$ ve $15$ ile çarpar, toplar ve $105$'in katlarını çıkarır [@oconnor2003sz].

1. $70$, $21$ ve $15$ sayılarının $3$, $5$ ve $7$ modülleri için @alg:rcrt-integers algoritmasındaki $e_1$, $e_2$, $e_3$ elemanları olduğunu gösterin ve $105$ modülünde idempotent olduklarını kontrol edin.
2. Kuralı kullanarak sayıyı bulun ve kontrol edin.
3. $4$, $5$ ve $9$ modülleri için $70$, $21$ ve $15$ sayılarının rolünü oynayan sayıları bulun.
:::

::: exercise exr:rcrt-qin {level=4 source=oconnor2003qj}
Qin Jiushao, 1247 tarihli incelemesinde modülleri ikişer ikişer aralarında asal olmayan sistemleri çözer. Önce modülleri, aynı çözümlere sahip ve ikişer ikişer aralarında asal modüllerle değiştirir [@oconnor2003qj].

1. $x \equiv a \pmod{12}$, $x \equiv b \pmod{18}$ sisteminin ancak ve ancak $a \equiv b \pmod 6$ ise bir çözümü olduğunu gösterin.
2. Çözüm varsa sistemin $x \equiv a \pmod 4$, $x \equiv b \pmod 9$ sistemiyle aynı olduğunu gösterin. $a = 5$ ve $b = 11$ için çözün.
3. $m_1, \dots, m_k$ modülleri verildiğinde, $m_i$ sayılarının, en küçük ortak katları aynı olan ve ikişer ikişer aralarında asal $n_i$ bölenlerini nasıl seçeceğinizi açıklayın. İpucu: her asal kuvveti, onu tamamen içeren bir modüle verin.
:::

::: exercise exr:rcrt-garner {level=4 source=knuth1997}
Garner yöntemi, $x \equiv a_i \pmod{m_i}$, $i = 1, \dots, k$ sisteminin çözümünü şöyle yazar:
$$ x = v_1 + v_2 m_1 + v_3 m_1 m_2 + \dots + v_k m_1 \cdots m_{k-1}, \qquad 0 \leq v_i < m_i . $$
Yöntemi [@knuth1997, Kısım 4.3.2] içinde okuyun.

1. $v_1 = a_1 \bmod m_1$ olduğunu ve $v_2 = (a_2 - v_1) c \bmod m_2$ olduğunu gösterin; burada $c$, $m_1$ sayısının $m_2$ modülündeki tersidir.
2. $v_i$ için genel adımı verin ve her $m_i$ bir sözcükse adımın yalnızca modüllerden küçük sayıları kullandığını gösterin.
3. Sunzi'nin problemini bu yöntemle çözün.
4. Sözcük işlemlerinin sayısını @alg:rcrt-integers algoritmasınınkiyle karşılaştırın.
:::

::: exercise exr:rcrt-multiply-go {level=2 compute=true}
`crt` paketini ve onun `MulModular` fonksiyonunu kullanın.

1. $1000$ ondalık basamaklı iki sayıyı çarpmak için $2^{31}$ altında kaç asal gerekir? Bunları `Primes` ile bulun.
2. $1000$ basamaklı $50$ rastgele sayı çiftini bu asallar üzerinden çarpın ve her sonucu `math/big` çarpımıyla karşılaştırın.
3. Çok az asalla tekrarlayın ve sonucun, çarpımın $M$ modülündeki değeri olduğunu kontrol edin.
4. İki yöntemin süresini ölçün ve sonucu @sec:rcrt-computing kısmındakilerle açıklayın.
:::

## Konuşalım

- $70$, $21$ ve $15$ sayıları, $3$, $5$ ve $7$ modüllerindeki her sistemi aynı anda çözer. Üç sayılık bir listenin neden yeterli olduğunu ve bunun bir küpün köşeleriyle ne ilgisi olduğunu bir arkadaşınıza açıklayın.
- Lagrange interpolasyonu ve Sunzi'nin problemi aynı teoremdir. $\mathbb{Z}$ yerine $F[x]$ alındığında ispatın hangi kısımlarının değiştiğini, hangilerinin aynı kaldığını tartışın.
- Çarpım olan bir halka yalnızca bir çarpanı sıfır ise tamlık bölgesidir. Sıfır bölenleri olmayan cisimlerin neden bu kadar çok örnekte çarpan olduğunu, çarpımların ise hiç olmadığını konuşun.
- Küçük bir proje: her $n \leq 100$ için $\mathbb{Z}/n$ halkasındaki idempotent elemanları ve $1$'in kareköklerini sayın. İki sayının farklı olduğu $n$ değerlerini bulun ve bunları açıklayın.
