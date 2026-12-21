---
title: n. mertebeden denklemler
source: content/N4-ordinary-differential-equations/02-linear-systems/06-lsys-order-n.md
source_hash: "45a7f46a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sabit katsayılı $n$. mertebeden doğrusal denklem,
$$ y^{(n)} + a_{n-1} y^{(n-1)} + \dots + a_1 y' + a_0 y = g(t) , $$
@eq:lsys-companion eşlik matrisiyle $\mathbf{x}' = C\mathbf{x} + g(t)\mathbf{e}_n$ sistemidir. Bu yüzden $g$'nin sürekli olduğu bütün aralıkta, $y(t_0), \dots, y^{(n-1)}(t_0)$ değerlerinin her seçimi için tek bir çözümü vardır. Homojen çözümleri de @cor:lsys-solution-space gereğince $n$ boyutlu bir uzay oluşturur. Denklemin yapısı, çözümlerine $C$'nin üstelinden daha hızlı bir yol açar.

## Karakteristik denklem

$d/dt$ türevi için $D$ yazın. $p(x) = x^n + a_{n-1}x^{n-1} + \dots + a_0$ polinomu için $p(D)y = y^{(n)} + a_{n-1}y^{(n-1)} + \dots + a_0 y$ yazın. Denklem $p(D)y = g$ olur. Cebir kuralları bu operatörler için geçerlidir: $p(D)q(D) = (pq)(D)$, çünkü türevler birbiriyle ve sabitlerle değişmelidir.

$De^{\lambda t} = \lambda e^{\lambda t}$ olduğundan $p(D)e^{\lambda t} = p(\lambda)e^{\lambda t}$ olur. Yani $e^{\lambda t}$, homojen denklemi ancak ve ancak $p(\lambda) = 0$ ise çözer. Bu, $p(D)y = 0$ denkleminin **karakteristik denklem**idir (characteristic equation). $p$ de eşlik matrisinin karakteristik polinomudur (@exr:lsys-companion). $\lambda$ katlı bir kök olduğunda daha çok çözüme ihtiyacımız vardır. Bu çözümler, üstel fonksiyonu operatörün öteki yanına geçiren bir kuraldan gelir.

::: lemma lem:lsys-shift (Kaydırma kuralı)
Her karmaşık $\lambda$ için ve $C^n$ sınıfından her $u$ fonksiyonu için $p(D)(e^{\lambda t}u) = e^{\lambda t}\,p(D + \lambda)u$ olur.
:::

::: proof
Çarpım kuralına göre $D(e^{\lambda t}u) = e^{\lambda t}(Du + \lambda u) = e^{\lambda t}(D + \lambda)u$. Bunu $k$ kez uygulamak $D^k(e^{\lambda t}u) = e^{\lambda t}(D + \lambda)^k u$ verir. Bu eşitlikleri $p$'nin katsayılarıyla toplayın.
:::

::: theorem thm:lsys-order-n-basis ($p(D)y = 0$ denkleminin çözümleri)
$p(x) = (x - \lambda_1)^{m_1} \cdots (x - \lambda_r)^{m_r}$ olsun ve $\lambda_j$ farklı karmaşık sayılar olsun. Şu $n$ fonksiyon
$$ t^k e^{\lambda_j t} \qquad (j = 1, \dots, r, \quad 0 \le k < m_j) $$ {#eq:lsys-basis}
$p(D)y = 0$ denkleminin karmaşık çözümlerinin bir tabanını oluşturur. $p$'nin katsayıları gerçekse, $b > 0$ olmak üzere her $t^k e^{(a \pm ib)t}$ çiftini $t^k e^{at}\cos bt$ ve $t^k e^{at}\sin bt$ ile değiştirdiğimizde gerçek çözümlerin bir tabanını elde ederiz.
:::

::: proof
Bu fonksiyonlar çözümdür. $p(x + \lambda_j) = s(x)\,x^{m_j}$ yazın, burada $s$ bir polinomdur. @lem:lsys-shift gereğince $k < m_j$ için $p(D)(t^k e^{\lambda_j t}) = e^{\lambda_j t} s(D) D^{m_j} t^k = 0$ olur.

Fonksiyonlar bağımsızdır. $r$ üzerinden tümevarımla şunu ispatlarız: $q_j$ polinomlar ve $\lambda_j$ farklı olmak üzere, her $t$ için $\sum_{j=1}^{r} q_j(t)e^{\lambda_j t} = 0$ ise bütün $q_j = 0$ olur. $r = 1$ için $e^{\lambda_1 t}$'ye bölün. Tümevarım adımı için $e^{-\lambda_r t}$ ile çarpın ve $D^{d + 1}$ uygulayın, burada $d$, $q_r$'nin derecesidir. Bu, $q_r$'yi yok eder ve @lem:lsys-shift gereğince geriye $\sum_{j < r} e^{(\lambda_j - \lambda_r)t} (D + \lambda_j - \lambda_r)^{d + 1} q_j = 0$ kalır. $\mu \ne 0$ için $(D + \mu)^{d + 1}q$ polinomu $q$ ile aynı dereceye sahiptir ve baş katsayısı $\mu^{d + 1}$ ile çarpılmıştır. $j < r$ için $\lambda_j - \lambda_r$ üsleri farklıdır, bu yüzden tümevarım varsayımı gereğince $(D + \lambda_j - \lambda_r)^{d + 1}q_j = 0$ olur, dolayısıyla $j < r$ için $q_j = 0$ çıkar. O zaman $q_r = 0$ da olur.

Böylece @eq:lsys-basis, $n$ bağımsız çözüm verir. Karmaşık çözümlerin uzayı, sisteme indirgeme ve karmaşık başlangıç değerleriyle @cor:lsys-solution-space gereğince $n$ boyutludur, bu yüzden bunlar bir tabandır. Katsayılar gerçekse $p(a - ib) = \overline{p(a + ib)}$ olur, bu yüzden $a \pm ib$ kökleri eşit katlılıklarla çiftler hâlinde gelir. $t^k e^{at}\cos bt$ fonksiyonu, $t^k e^{(a + ib)t}$ ile $t^k e^{(a - ib)t}$ toplamının yarısıdır. $t^k e^{at}\sin bt$ fonksiyonu ise farklarının $1/(2i)$ katıdır. Yani iki gerçek fonksiyon, çiftle aynı karmaşık uzayı gerer ve yeni liste yine karmaşık çözümlerin bir tabanıdır. Üyeleri gerçektir. Gerçek bir $y$ çözümü bunların karmaşık bir bileşimidir ve $y = \operatorname{Re} y$ de katsayıların gerçek kısımlarıyla kurulan bileşimdir.
:::

::: example ex:lsys-three-springs (Üç sönüm)
$y'' + cy' + y = 0$ yayı için karakteristik denklem $\lambda^2 + c\lambda + 1 = 0$ ve kökler $\lambda = -c/2 \pm \sqrt{c^2/4 - 1}$ olur.

- $c = 3$ için kökler gerçektir, $-0.382$ ve $-2.618$, ve $y = c_1 e^{-0.382t} + c_2 e^{-2.618t}$ olur. Yay [aşırı sönümlü]{.idx}dür: yavaşça durgun konuma döner ve $0$'ı en çok bir kez keser.
- $c = 2$ için $-1$ kökü çift katlıdır ve $y = (c_1 + c_2 t)e^{-t}$ olur. Yay [kritik sönümlü]{.idx}dür.
- $c = 1$ için kökler $-\frac12 \pm \frac{\sqrt 3}{2}i$ ve $y = e^{-t/2}(c_1 \cos \frac{\sqrt 3}{2}t + c_2 \sin \frac{\sqrt 3}{2}t)$ olur. Yay [az sönümlü]{.idx}dür: genliği azalarak salınır.

@sec:lsys-planar dilinde bunlar bir düğüm, bir dejenere düğüm ve bir odaktır.
:::

## Belirsiz katsayılar

Zorlama terimi $g$, bir polinom çarpı bir üstel fonksiyon ise aynı türden bir özel çözüm vardır ve onu katsayıları için doğrusal denklemler çözerek buluruz. Bu, **belirsiz katsayılar** (undetermined coefficients) yöntemidir.

::: proposition prop:lsys-undetermined (Belirsiz katsayılar)
$g(t) = q(t)e^{\mu t}$ olsun, burada $q$ derecesi $d$ olan bir polinom ve $\mu$ karmaşık bir sayıdır. $m \ge 0$, $\mu$'nün $p$'nin kökü olarak katlılığı olsun ($p(\mu) \ne 0$ ise $m = 0$). O zaman $p(D)y = g$ denkleminin, derecesi en çok $d$ olan bir $Q$ polinomuyla $y = t^m Q(t)e^{\mu t}$ biçiminde tek bir çözümü vardır.
:::

::: proof
$p(x + \mu) = s(x)x^m$ yazın, burada $s(0) \ne 0$. @lem:lsys-shift gereğince $s(D)D^m(t^m Q) = q$ olmasını isteriz. $V$, derecesi en çok $d$ olan polinomların uzayı olsun. $Q \mapsto D^m(t^m Q)$ dönüşümü $t^k$'yi $\frac{(k + m)!}{k!}t^k$'ya götürür, bu yüzden $V$'yi $V$ üzerine birebir gönderir. $s(D)$ dönüşümü $t^k$'yi $s(0)t^k$ artı daha düşük dereceli terimlere götürür, yani $V$ üzerinde sıfırdan farklı $s(0)$ köşegenli üçgensel bir dönüşümdür ve o da tersinirdir. Bileşke $V$ üzerinde tersinirdir ve tek bir $Q$ vardır.
:::

Sinüs ya da kosinüs biçimli bir kuvvet, bir üstel fonksiyonun gerçek kısmıdır: $\cos \omega t = \operatorname{Re} e^{i\omega t}$. Karmaşık çözümün gerçek kısmı da gerçek denklemi çözer. @ex:lsys-forced-spring bunu yay için yaptı.

::: example ex:lsys-undetermined (İki kuvvet)
1. $y'' - y = e^t$ için $\mu = 1$ sayısı $p(x) = x^2 - 1$'in basit bir köküdür, bu yüzden $y = Ate^t$ deneriz. Burada $p(x + 1) = x^2 + 2x$ ve $(D^2 + 2D)(At) = 2A = 1$ olur. Yani $y = \frac12 te^t$ ve genel çözüm $\frac12 te^t + c_1 e^t + c_2 e^{-t}$ olur.
2. $y'' + y = \cos t$ için $\mu = i$ sayısı $x^2 + 1$'in basit bir köküdür. $y = \operatorname{Re}(Ate^{it})$ deneyin: $p(x + i) = x^2 + 2ix$ ifadesi $2iA = 1$ verir, $A = -\frac{i}{2}$ olur ve $y = \operatorname{Re}(-\frac{i}{2}te^{it}) = \frac12 t\sin t$ bulunur.
:::

Kuvvet sınırlı kalsa da ikinci çözüm sınırsız büyür. Kuvvet, yayın doğal frekansında iter ve her salınım bir öncekine eklenir.

## Rezonans

$y'' + cy' + \omega_0^2 y = \cos \omega t$ yayının durağan durumunun genliği @eq:lsys-amplitude ile verilir:
$$ a(\omega) = \frac{1}{\sqrt{(\omega_0^2 - \omega^2)^2 + c^2\omega^2}} . $$
Bir sistemin doğal frekansına yakın bir zorlama frekansında oluşan büyük genliğe **rezonans** (resonance) denir.

::: proposition prop:lsys-resonance (Rezonans eğrisi)
$\omega_0 > 0$ ve $c > 0$ olsun. $c^2 < 2\omega_0^2$ ise $a(\omega)$ genliği, $\omega > 0$ üzerinde maksimumuna $\omega_r = \sqrt{\omega_0^2 - c^2/2}$ noktasında ulaşır ve maksimum değeri şudur:
$$ a(\omega_r) = \frac{1}{c\sqrt{\omega_0^2 - c^2/4}} . $$ {#eq:lsys-resonance-peak}
$c^2 \ge 2\omega_0^2$ ise $a$, $(0, \infty)$ üzerinde azalır. $c = 0$ ve $\omega = \omega_0$ için denklemin $t\sin(\omega_0 t)/(2\omega_0)$ sınırsız çözümü vardır.
:::

::: proof
$u = \omega^2$ ve $h(u) = (\omega_0^2 - u)^2 + c^2 u$ alın, böylece $a = h^{-1/2}$ olur. O zaman $h'(u) = 2(u - \omega_0^2) + c^2$ olur. Bu, $u = \omega_0^2 - c^2/2$ noktasında sıfırdır, öncesinde negatif, sonrasında pozitiftir. Bu nokta pozitifse $h$ minimumuna orada ulaşır ve $h = c^4/4 + c^2(\omega_0^2 - c^2/2) = c^2(\omega_0^2 - c^2/4)$ olur. Aksi hâlde $h$, $u > 0$ üzerinde artar. $c = 0$ durumu, $1$ yerine $\omega_0$ alınmış hâliyle @ex:lsys-undetermined örneğinin ikinci maddesidir.
:::

::: lean prop:lsys-resonance
:::

Küçük sürtünmede tepe, $\omega_0$'a yakındır ve yüksekliği yaklaşık $1/(c\omega_0)$'dır, bu yüzden sürtünmeyi yarıya indirmek tepeyi iki katına çıkarır. @fig:lsys-resonance eğrileri gösteriyor. Mühendisler köprüleri, binaları ve makineleri, karşılaştıkları kuvvetlerin frekansları tepelerden uzak kalacak biçimde tasarlar.

::: figure fig:lsys-resonance {fig=n4-lsys-resonance width=0.75}
$c = 0.25$, $0.5$ ve $1$ için $y'' + cy' + y = \cos \omega t$ denkleminin durağan durumunun $a(\omega)$ genliği. Tepeler noktalarla işaretli $\omega_r = \sqrt{1 - c^2/2}$ konumlarındadır ve yükseklikleri $4.03$, $2.07$ ve $1.15$'tir. $\omega = 0$ noktasında her eğri statik uzama olan $1$'den başlar.
:::

Sürtünme yokken ve $\omega$, $\omega_0$'a yakın ama ona eşit değilken durgun hâlden başlayan çözüm, frekansları birbirine yakın iki kosinüsün toplamıdır. $y(0) = y'(0) = 0$ olan $y'' + y = \cos 0.9t$ için belirsiz katsayılar $\cos(0.9t)/0.19$ özel çözümünü verir ve başlangıç değerleri $-\cos(t)/0.19$ terimini ekler:
$$ y = \frac{\cos 0.9t - \cos t}{0.19} = \frac{2}{0.19}\sin(0.05t)\sin(0.95t) . $$
Hızlı $\sin 0.95t$ salınımı, yavaş $\pm 10.5\sin 0.05t$ zarfının içinde durur. Bunlar [vuruş]{.idx}lardır; @fig:lsys-opening içinde iki bağlı kütle için gösterilen aktarımın aynısıdır. @fig:lsys-beats vuruşları gösteriyor.

::: figure fig:lsys-beats {fig=n4-lsys-beats width=0.9}
Vuruşlar: $y'' + y = \cos 0.9t$ denkleminin durgun hâlden başlayan çözümü ve $\pm(2/0.19)\sin 0.05t$ zarfı (kesikli). Genlik $t = 10\pi$ anında $10.5$'e kadar büyür ve $t = 20\pi$ anında yeniden $0$'a düşer.
:::

::: check chk:lsys-order-n
1. $y''' - y = 0$ denkleminin gerçek çözümlerinin bir tabanını verin.
2. Belirsiz katsayılar yöntemi, $y'' - 2y' + y = te^t$ için hangi biçimi kullanır?
3. $y'' + cy' + 4y = \cos \omega t$ yayının, bir $\omega > 0$ için rezonans tepesi olması hangi $c$ değerleri için geçerlidir?
:::
