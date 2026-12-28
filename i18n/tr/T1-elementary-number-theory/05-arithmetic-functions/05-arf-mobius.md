---
title: Möbius ters çevirme
source: content/T1-elementary-number-theory/05-arithmetic-functions/05-arf-mobius.md
source_hash: "1785e2d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbf{1}$ sabit fonksiyonu için $\mathbf{1}(1) = 1$ olduğundan Dirichlet tersi vardır. Bu ters, Möbius fonksiyonudur. Bu tek olgu, bölenler üzerindeki her toplamı tersine çevirir.

::: proposition prop:arf-mobius-sum (Bölenler üzerinde mu toplamı)
Her $n \geq 1$ için,
$$
\sum_{d \mid n} \mu(d) = \begin{cases} 1 & \text{eğer } n = 1, \\ 0 & \text{eğer } n > 1. \end{cases}
$$
Başka bir deyişle, $\mu * \mathbf{1} = \varepsilon$ olur.
:::

::: proof
İki taraf da çarpımsaldır; sol taraf @thm:arf-multiplicative-sum gereğince. $a \geq 1$ olmak üzere bir $p^a$ asal kuvvetinde sol taraf $\mu(1) + \mu(p) = 1 - 1 = 0$ olur, çünkü $j \geq 2$ için $\mu(p^j) = 0$'dır. Bu, $\varepsilon(p^a) = 0$ ile uyuşur.
:::

::: lean prop:arf-mobius-sum
:::

Doğrudan görmek için $n > 1$ sayısının $r \geq 1$ farklı asal çarpanı olsun. $n$'nin karesiz bölenleri bu asalların alt kümelerinin çarpımlarıdır ve bunlardan $\binom{r}{j}$ tanesinin $j$ çarpanı vardır. Dolayısıyla toplam $\sum_j (-1)^j \binom{r}{j} = (1 - 1)^r = 0$ olur.

::: theorem thm:arf-mobius-inversion (Möbius ters çevirme)
$f$ ve $g$ aritmetik fonksiyonlar olsun. O zaman şu geçerlidir:
$$
g(n) = \sum_{d \mid n} f(d) \ \text{ şu değerlerin her biri için: } n \quad \text{ancak ve ancak} \quad f(n) = \sum_{d \mid n} \mu(d) \, g(n/d) \ \text{ şu değerlerin her biri için: } n .
$$
:::

::: proof
Soldaki önerme $g = f * \mathbf{1}$ olduğunu, sağdaki önerme $f = g * \mu$ olduğunu söyler. $g = f * \mathbf{1}$ ise @prop:arf-convolution-rules ve @prop:arf-mobius-sum gereğince $g * \mu = f * (\mathbf{1} * \mu) = f * \varepsilon = f$ olur. $f = g * \mu$ ise aynı yolla $f * \mathbf{1} = g * (\mu * \mathbf{1}) = g$ olur.
:::

::: lean thm:arf-mobius-inversion
:::

Bu denkliğe **Möbius ters çevirme formülü** (Möbius inversion formula) denir. Möbius bunu 1832'de, serilerin ters çevrilmesi üzerine yazdığı bir makalede buldu [@mobius1832]. Bir $g(n)$ niceliği, daha basit bir $f(d)$ niceliğinin $n$'nin $d$ bölenleri üzerindeki toplamı olduğunda, formül $f$'yi geri verir. @fig:arf-mobius içindeki resim, formülün kullandığı $\mu$ değerlerini gösteriyor.

::: figure fig:arf-mobius {fig=t1-arf-mobius width=0.95}
$n \leq 100$ için Möbius fonksiyonu: $\mu(n) = 1$ olan yerlerde yukarı doğru mavi bir çentik (31 kez), $\mu(n) = -1$ olan yerlerde aşağı doğru camgöbeği bir çentik (30 kez), $\mu(n) = 0$ olan yerlerde gri bir nokta (39 kez). Turuncu çizgi $M(n) = \mu(1) + \dots + \mu(n)$ kısmi toplamıdır; burada $-4$ ile 2 arasında kalır.
:::

$M(x) = \sum_{n \leq x} \mu(n)$ kısmi toplamı Mertens fonksiyonudur. Resimde küçük kalıyor. $M(x)/x$ oranının 0'a yakınsadığı önermesinin, Bölüm 10'da ifade edilen asal sayı teoremine denk olduğu bilinir.

::: proposition prop:arf-phi-mobius (Ters çevirmeyle phi)
Her $n \geq 1$ için,
$$
\varphi(n) = \sum_{d \mid n} \mu(d) \, \frac{n}{d} = n \prod_{p \mid n} \Big( 1 - \frac{1}{p} \Big) .
$$
:::

::: proof
@thm:ord-sum-phi, $\mathrm{id} = \varphi * \mathbf{1}$ olduğunu söyler, dolayısıyla @thm:arf-mobius-inversion gereğince $\varphi = \mathrm{id} * \mu$ olur. Bu, toplamın kendisidir. Yalnızca karesiz bölenler katkı yapar ve bunlar $n$'nin asallarının alt kümelerinin çarpımlarıdır. Böylece toplam, $n$ çarpı $\prod_{p \mid n} (1 - 1/p)$ çarpımının açılımıdır.
:::

::: lean prop:arf-phi-mobius
:::

::: example ex:arf-mangoldt-inversion (Ters çevirmeyle von Mangoldt fonksiyonu)
$n = p_1^{a_1} \cdots p_r^{a_r}$ olsun. $\Lambda(d) \neq 0$ olan $d$ bölenleri, $1 \leq j \leq a_i$ için $p_i^j$ kuvvetleridir ve her biri $\log p_i$ katkı yapar. Böylece şu bulunur:
$$
\sum_{d \mid n} \Lambda(d) = \sum_{i=1}^{r} a_i \log p_i = \log n .
$$
Ters çevirmeyle $\Lambda(n) = \sum_{d \mid n} \mu(d) \log(n/d) = -\sum_{d \mid n} \mu(d) \log d$ olur. Son adımda $n > 1$ için $\sum_{d \mid n} \mu(d) \log n = 0$ olduğu kullanılır. Bölüm 10 bu özdeşlikten yola çıkar.
:::

## Kolyeler ve indirgenemez polinomlar

F1, Fermat'nın küçük teoremini boncuk dizgilerini sayarak ispatladı (@fig:necklaces). Möbius ters çevirmesi bu sayımı her uzunluk için tamamlar. $a$ tane renk sabitleyin. Bir $s = (c_0, \dots, c_{n-1})$ dizgisinin $n$ döndürmesinin hepsi farklıysa bu dizgiye ilkel denir.

::: proposition prop:arf-irreducible-count (İlkel dizgiler ve kolyeler)
$P_a(n)$, $a$ renkli ve $n$ uzunluğundaki ilkel dizgilerin sayısı olsun. O zaman şu eşitlikler sağlanır:
$$
\sum_{d \mid n} P_a(d) = a^n, \qquad P_a(n) = \sum_{d \mid n} \mu(d) \, a^{n/d} ,
$$
ayrıca $n$, $P_a(n)$'yi böler. $P_a(n)/n$ oranı, ilkel kolyelerin, yani ilkel dizgilerin döndürmeye göre sınıflarının sayısıdır.
:::

::: proof
$s$, $n$ uzunluğunda bir dizgi olsun. $0 < k \leq n$ için, $k$ kadar döndürme $s$'yi aynı bırakıyorsa $k$'ye $s$'nin bir periyodu deyin. İki periyodun toplamı, $n$ modülünde indirgenince yine bir periyottur ya da 0'dır. $d$ en küçük periyot olsun. Herhangi bir $k$ periyodunu $d$'ye bölünce kalan yine bir periyottur ya da 0'dır ve $d$'den küçüktür, dolayısıyla 0'dır. Demek ki periyotlar $d$'nin katlarıdır ve $n$ bir periyot olduğundan $d \mid n$ olur.

Böylece $s$, $(c_0, \dots, c_{d-1})$ bloğunun $n/d$ kez tekrarıdır ve bu blok $d$ uzunluğunda ilkel bir dizgidir. Tersine, $d \mid n$ uzunluğundaki her ilkel blok tekrarlanınca en küçük periyodu $d$ olan bir dizgi verir. Bütün $a^n$ dizgiyi en küçük periyotlarına göre ayırmak birinci formülü, @thm:arf-mobius-inversion ise ikinciyi verir. İlkel bir dizginin döndürmeleri ilkeldir ve hepsi farklıdır, bu yüzden ilkel dizgiler $n$'er elemanlı sınıflara ayrılır.
:::

$n = p$ asalı için formül $P_a(p) = a^p - a$ verir ve $p \mid a^p - a$ yine Fermat'nın küçük teoremidir. $a = 2$ ve $n = 1, \dots, 8$ için ilkel kolye sayıları $2, 1, 2, 3, 6, 9, 18, 30$'dur. Örneğin $n = 4$ için $(16 - 4)/4 = 3$ çıkar: $0001$, $0011$ ve $0111$ sınıfları.

Aynı sayılar polinomları da sayar. $N_p(n)$, bir $p$ asalı modülünde $n$. dereceden monik indirgenemez polinomların sayısı olsun. Sonlu cisimlerle ilgili, A5'te ispatlanan bir teorem, $x^{p^n} - x$ polinomunun, derecesi $n$'yi bölen ve $p$ modülünde monik indirgenemez olan bütün polinomların çarpımı olduğunu söyler. Dereceleri karşılaştırınca $\sum_{d \mid n} d \, N_p(d) = p^n$ bulunur ve Möbius ters çevirmesi şunu verir:
$$
N_p(n) = \frac{1}{n} \sum_{d \mid n} \mu(d) \, p^{n/d} = \frac{P_p(n)}{n} .
$$
Yani $p$ modülünde $n$. dereceden indirgenemez polinomların sayısı, $p$ renkle $n$ uzunluğundaki ilkel kolyelerin sayısına eşittir. 2 modülünde 4. dereceden 3 tane vardır: $x^4 + x + 1$, $x^4 + x^3 + 1$ ve $x^4 + x^3 + x^2 + x + 1$. `arith` paketinin testleri, 2, 3 ve 5 modülünde küçük dereceli bütün monik polinomları listeler, çarpımları eler ve sayıları formülle karşılaştırır.

## Çarpım biçimi

Möbius ters çevirmesinin çarpımsal bir ikizi vardır. $F$ ve $G$ pozitif değerler alıyorsa, ancak ve ancak her $n$ için $F(n) = \prod_{d \mid n} G(n/d)^{\mu(d)}$ ise her $n$ için $G(n) = \prod_{d \mid n} F(d)$ olur. Logaritma alın ve @thm:arf-mobius-inversion teoremini $\log F$ ile $\log G$ için uygulayın. Bölüm 10, $x^n - 1 = \prod_{d \mid n} \Phi_d(x)$ ile tanımlanan $\Phi_n(x)$ siklotomik polinomlarını inceler. Çarpım biçimi şunu verir:
$$
\Phi_n(x) = \prod_{d \mid n} \big( x^{n/d} - 1 \big)^{\mu(d)}, \qquad \text{yani} \quad \Phi_6(x) = \frac{(x^6 - 1)(x - 1)}{(x^3 - 1)(x^2 - 1)} = x^2 - x + 1 .
$$

::: check chk:arf-mobius
1. $\sum_{d \mid 60} \mu(d)$ ve $\sum_{d \mid 60} \mu(d) \, 60/d$ değerlerini hesaplayın.
2. 2 renkle 6 uzunluğundaki ilkel kolyeleri saymak için @prop:arf-irreducible-count önermesini kullanın ve kolyeleri listeleyin.
3. 5 modülünde 2. dereceden ve 3 modülünde 3. dereceden monik indirgenemez polinomları sayın.
:::
