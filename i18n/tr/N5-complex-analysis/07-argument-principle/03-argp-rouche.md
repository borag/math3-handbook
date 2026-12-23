---
title: Rouché teoremi
source: content/N5-complex-analysis/07-argument-principle/03-argp-rouche.md
source_hash: "1ca0fb97"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$ fonksiyonunun bir eğrinin içindeki sıfırlarını saymak için $f$ ile, sıfırlarını bildiğimiz daha basit bir $g$ fonksiyonunu karşılaştırabiliriz. İki fonksiyon eğri üzerinde, $f$'nin büyüklüğüne göre birbirine yakınsa, eğrinin içinde aynı sayıda sıfıra sahiptirler.

## Teorem

::: theorem thm:argp-rouche (Rouché teoremi) {lean="none: rests on thm:argp-argument-principle"}
$U$ açık olsun ve $f$ ile $g$, $U$ üzerinde holomorf olsun. $\Gamma$, $U$ içinde bir döngü olsun ve her $w \notin U$ için $n(\Gamma, w) = 0$ olsun. Eğer
$$ |f(z) - g(z)| < |f(z)| \qquad \text{şu değerlerin her biri için: } z \in \Gamma^* , $$ {#eq:argp-rouche}
ise $\sum_a n(\Gamma, a) \, m_a(f) = \sum_a n(\Gamma, a) \, m_a(g)$ olur. Burada $m_a(f)$ ve $m_a(g)$, $f$ ve $g$ fonksiyonlarının $a$ noktasındaki sıfırlarının mertebeleridir. Özel olarak, $\gamma$ eğrisi $\bar D \subseteq U$ olan sınırlı bir $D$ bölgesinin çevresinde bir kez dolanıyorsa, $f$ ve $g$ fonksiyonlarının $D$ içindeki sıfır sayıları aynıdır.
:::

::: proof
@eq:argp-rouche gereğince $\Gamma^*$ üzerinde $f(z) \ne 0$ ve $g(z) \ne 0$ olur. $U$ içinde $f \ne 0$ ve $g \ne 0$ olan noktaların kümesi $V$, $\Gamma^*$'ı içerir ve $V$ üzerinde $h = g/f$ oranı holomorftur. @eq:argp-rouche eşitsizliğini $|f(z)|$ ile bölmek, $\Gamma^*$ üzerinde $|1 - h(z)| < 1$ verir. Yani $h \circ \Gamma$'nın her kapalı eğrisi $D(1, 1)$ diskinin içinde kalır. $\mathbb{C} \setminus D(1, 1)$ kümesi bağlantılıdır, sınırsızdır ve $0$'ı içerir. Bu yüzden $0$, görüntünün tümleyeninin sınırsız bileşenindedir ve @thm:cint-index-integer gereğince $n(h \circ \Gamma, 0) = 0$ olur. @eq:argp-substitution ve @eq:argp-log-rules gereğince
$$ \frac{1}{2\pi i} \oint_\Gamma \frac{g'}{g} \, dz - \frac{1}{2\pi i} \oint_\Gamma \frac{f'}{f} \, dz = \frac{1}{2\pi i} \oint_\Gamma \frac{h'}{h} \, dz = n(h \circ \Gamma, 0) = 0 . $$
$U_0$, $U$'nun $\Gamma^*$ ile kesişen bileşenlerinin birleşimi olsun. $U_0$ açıktır ve ne $f$ ne de $g$, $U_0$'ın bir bileşeninde özdeş olarak $0$'dır. $W$, $U$'nun başka bir bileşeniyse, kapanışı bağlantılıdır ve $\Gamma^*$ ile kesişmez, sınır noktaları da $U$'nun dışındadır. Bu yüzden indis $\bar W$ üzerinde sabittir ve sınır noktalarında $0$'dır. Dolayısıyla her $w \notin U_0$ için $n(\Gamma, w) = 0$ olur. $U_0$ üzerinde @thm:argp-argument-principle gereğince iki integral de teoremdeki toplamlardır.
:::

@thm:argp-rouche teoremine **Rouché teoremi** (Rouché's theorem) deriz. Teorem çoğu zaman $g = f + h$ ile ifade edilir: eğri üzerinde $|h| < |f|$ ise $f + h$ fonksiyonunun içeride $f$ kadar sıfırı vardır. $h$ fonksiyonu, sayımı değiştiremeyecek kadar küçük bir pertürbasyondur.

Bunu $0$ noktasındaki bir direğin çevresinde yapılan bir yürüyüş olarak düşünebilirsiniz. Bir adam $f(\gamma)$ boyunca yürür, köpeği ise $g(\gamma)$ boyunca yürür. Köpeğin tasması her zaman adamdan direğe olan uzaklıktan kısadır. O zaman köpek direğin çevresinde adamla aynı sayıda dolanır. @fig:argp-rouche böyle bir yürüyüşü gösteriyor.

::: figure fig:argp-rouche {fig=n5-argp-rouche width=0.5}
Birim çemberin $f(z) = z^3 - 3z/10$ (adam) ve $g(z) = f(z) + 7/20 + z/4$ (köpek) altındaki görüntüleri. $f(z)$'den $g(z)$'ye giden tasma $40$ noktada çizilmiştir. Çember üzerinde $|f| \ge 7/10$ ve tasma en fazla $3/5$ uzunluğundadır, bu yüzden $0$'dan hiç geçmez. İki eğri de $0$ çevresinde üç kez dolanır.
:::

## Cebirin temel teoremi yeniden

$n \ge 1$ olmak üzere $p(z) = z^n + c_{n-1} z^{n-1} + \dots + c_0$ olsun. $f(z) = z^n$ alın ve $R > \max(1, |c_0| + \dots + |c_{n-1}|)$ olsun. $|z| = R$ üzerinde
$$ |p(z) - z^n| \le \sum_{k < n} |c_k| R^k \le R^{n-1} \sum_{k < n} |c_k| < R^n = |z^n| . $$
Rouché teoremi gereğince $p$'nin $D(0, R)$ içinde, $z^n$ gibi, $n$ sıfırı vardır. Bu, cebirin temel teoremini (@thm:cif-fta) ikinci kez ispatlar, üstelik sıfırların sayısını ve büyüklüklerine bir sınırı da verir.

Aynı karşılaştırma, polinomların disklerdeki ve dairesel halkalardaki sıfırlarını verir. Bir çember üzerinde polinomun orada en büyük olan terimini seçin ve polinomu bu terimle karşılaştırın.

::: example ex:argp-quintic (Dairesel halkadaki sıfırlar)
$p(z) = z^5 + 3z + 1$ olsun. $|z| = 1$ üzerinde $p$'yi $f(z) = 3z$ ile karşılaştırın. O zaman $|p - f| = |z^5 + 1| \le 2 < 3 = |f|$ olur, yani $p$'nin birim diskte, $3z$ gibi, tek bir sıfırı vardır. $|z| = 2$ üzerinde $z^5$ ile karşılaştırın: $|3z + 1| \le 7 < 32$, yani $p$'nin $D(0, 2)$ içinde beş sıfırı vardır. $|z| = 1$ çemberi üzerinde hiç sıfır yoktur. Bu yüzden dört sıfır $1 < |z| < 2$ dairesel halkasındadır. @fig:argp-annulus bunları gösteriyor.
:::

::: figure fig:argp-annulus {fig=n5-argp-annulus width=0.45}
$z^5 + 3z + 1$ fonksiyonunun sıfırları ve Rouché sayımının $|z| = 1$ ve $|z| = 2$ çemberleri. $-0.33$ yakınındaki bir sıfır birim diskte, dört sıfır ise modülleri $1.26$ ve $1.37$ olan gölgeli dairesel halkadadır.
:::

## Sıfırlar katsayılara sürekli olarak bağlıdır

::: corollary cor:argp-roots-continuous (Kökler sürekli hareket eder) {lean="none: rests on thm:argp-rouche"}
$p$, derecesi $n$ olan ve $a$ noktasında mertebesi $m$ olan bir sıfırı bulunan bir polinom olsun ve $\varepsilon > 0$, $a$'dan $p$'nin diğer sıfırlarına olan uzaklıktan küçük olsun. O zaman öyle bir $\eta > 0$ vardır ki, katsayıları $p$'nin katsayılarından $\eta$'dan az farklı olan ve derecesi en fazla $n$ olan her $q$ polinomunun $D(a, \varepsilon)$ içinde tam olarak $m$ sıfırı vardır.
:::

::: proof
$C(a, \varepsilon)$ çemberi $p$'nin hiçbir sıfırını içermez, bu yüzden $\delta = \min_{|z - a| = \varepsilon} |p(z)| > 0$ olur. $\rho = |a| + \varepsilon$ olsun. $q - p$'nin her katsayısının modülü $\eta$'dan küçükse, çember üzerinde $|q(z) - p(z)| < \eta (1 + \rho + \dots + \rho^n)$ olur. $\eta (1 + \rho + \dots + \rho^n) \le \delta$ olacak şekilde $\eta$ seçin. O zaman çember üzerinde $|q - p| < |p|$ olur ve @thm:argp-rouche gereğince $q$'nun $D(a, \varepsilon)$ içinde $m$ sıfırı vardır.
:::

Küçük bir değişiklikle çift katlı bir sıfır iki basit sıfıra ayrılabilir, $z^2 - \eta$ bunu gösterir. Ama bu ikisi eski sıfırın yakınında kalır. Sürekli hareket ederler, ama pürüzsüz biçimde değil: $\pm \sqrt{\eta}$, $\eta$'dan daha hızlı hareket eder.

::: check chk:argp-rouche
1. $z^4 + 6z + 3$ polinomunun birim diskte bir, $D(0, 2)$ içinde dört sıfırı olduğunu gösterin.
2. $z^6 - 5z^4 + z - 1$ polinomunun birim diskte kaç sıfırı vardır?
3. Birim çember üzerinde, $f(z) = z$ ve $g(z) = 2z$ için @eq:argp-rouche geçerli midir? $f$ ile $g$'nin rolleri yer değiştirince geçerli midir?
:::
