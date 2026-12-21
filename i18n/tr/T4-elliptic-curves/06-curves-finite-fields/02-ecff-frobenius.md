---
title: Frobenius endomorfizması
source: content/T4-elliptic-curves/06-curves-finite-fields/02-ecff-frobenius.md
source_hash: "e89b2688"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{F}_q$ üzerindeki noktaları saymakla ayırt etmek zordur. Daha iyi bir fikir, karakteristiği $p$ olan bütün sonlu cisimleri tek bir cisimde toplamak ve $E(\mathbb{F}_q)$'yu orada bir dönüşümün sabit noktaları olarak bulmaktır.

## Kapanış üzerindeki noktalar

$\mathbb{F}_q$'nun bir cebirsel kapanışını $\overline{\mathbb{F}}_q$ olarak sabitleyin (@def:aclo-closure). Bu aynı zamanda $\mathbb{F}_p$'nin de bir cebirsel kapanışıdır. @prop:aclo-fpbar gereğince bu cisim, her $n \ge 1$ için $q^n$ elemanlı tek bir cisim içerir; bu cisim $x^{q^n} - x$ polinomunun köklerinin kümesidir. Ona $\mathbb{F}_{q^n}$ deriz ve $m \mid n$ ise $\mathbb{F}_{q^m} \subseteq \mathbb{F}_{q^n}$ olur. $\overline{\mathbb{F}}_q$'nun her elemanı bir $\mathbb{F}_{q^n}$ içindedir. Böylece $E(\overline{\mathbb{F}}_q)$, $E(\mathbb{F}_{q^n})$ sonlu gruplarının birleşimidir ve her noktası sonlu mertebelidir.

::: definition def:ecff-frobenius (Frobenius endomorfizması)
$E$, $\mathbb{F}_q$ üzerinde bir eliptik eğri olsun. $E$'nin **Frobenius endomorfizması** (Frobenius endomorphism), şu şekilde verilen $\varphi : E(\overline{\mathbb{F}}_q) \to E(\overline{\mathbb{F}}_q)$ dönüşümüdür:
$$ \varphi(x, y) = (x^q, y^q) , \qquad \varphi(O) = O . $$
:::

$q = p$ için bu dönüşüm her koordinatın $p$. kuvvetini alır; bu, @def:ffld-frobenius içindeki $\operatorname{Fr}$ Frobenius otomorfizmasıdır. $q = p^k$ için her koordinatta $\operatorname{Fr}^k$ olur.

::: proposition prop:ecff-frobenius-hom (Frobenius bir homomorfizmadır)
$E$, $\mathbb{F}_q$ üzerinde bir eliptik eğri olsun.

(a) $\varphi$, $E(\overline{\mathbb{F}}_q)$'yu kendi içine dönüştürür ve birebir örtendir.

(b) Her $P$ ve $Q$ noktası için $\varphi(P + Q) = \varphi(P) + \varphi(Q)$ olur.

(c) Her $n \ge 1$ için bir $P$ noktası, ancak ve ancak $\varphi^n(P) = P$ ise $E(\mathbb{F}_{q^n})$ içindedir. Yani $E(\mathbb{F}_{q^n})$, $\varphi^n - 1 : P \mapsto \varphi^n(P) - P$ homomorfizmasının çekirdeğidir.
:::

::: proof
$\overline{\mathbb{F}}_q$ üzerinde $\sigma(a) = a^q$ olsun. Bu, Frobenius dönüşümünün bir kuvveti olarak bir halka homomorfizmasıdır (@prop:idom-frobenius-hom) ve tanım kümesi bir cisim olduğu için birebirdir. Her $\mathbb{F}_{q^n}$ sonlu cismini kendi içine birebir dönüştürür, dolayısıyla örtendir. Her eleman bir $\mathbb{F}_{q^n}$ içinde olduğundan $\sigma$, $\overline{\mathbb{F}}_q$'nun bir otomorfizmasıdır. @prop:ffld-roots-xq gereğince her $a \in \mathbb{F}_q$ için $\sigma(a) = a$ olur; yani $\sigma$, $E$'nin $a_i$ katsayılarını sabit bırakır.

*(a) maddesi.* $\sigma$'yı $y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6$ denklemine uygulayın. $\sigma$ toplamları ve çarpımları korur ve her $a_i$'yi sabit bırakır; bu yüzden $(\sigma(x), \sigma(y))$ ikilisi aynı denklemi sağlar. Böylece $\varphi(P)$, $E$ üzerindedir. Ters dönüşüm iki koordinata da $\sigma^{-1}$'i uygular, dolayısıyla $\varphi$ birebir örtendir.

*(b) maddesi.* @prop:glaw-formulas gereğince $P + Q$, $P$ ve $Q$'nun koordinatlarından, katsayıları $\mathbb{F}_q$ içinde olan rasyonel ifadelerle hesaplanır. $P = O$, $Q = -P$, $P = Q$ ve genel durum arasındaki seçim, $x_1 = x_2$ ya da $y_1 + y_2 + a_1x_2 + a_3 = 0$ gibi bu tür ifadeler arasındaki eşitliklere bağlıdır. $\sigma$ otomorfizması her eşitliği korur ve katsayılarını sabit bıraktığı her rasyonel ifadeyle sıra değiştirir. Bu yüzden $\sigma$'yı $P + Q$'nun koordinatlarına uygulamak, $\varphi(P) + \varphi(Q)$'nun koordinatlarını verir. $O$ içeren durumlarda $\varphi(O) = O$ olduğu için eşitlik geçerlidir.

*(c) maddesi.* $\varphi^n(x, y) = (x^{q^n}, y^{q^n})$ olur. $a \in \overline{\mathbb{F}}_q$ elemanı, ancak ve ancak $x^{q^n} - x$ polinomunun bir kökü ise, yani $a \in \mathbb{F}_{q^n}$ ise $a^{q^n} = a$ eşitliğini sağlar. Böylece $\varphi^n(P) = P$ olması, ancak ve ancak iki koordinatın da $\mathbb{F}_{q^n}$ içinde olmasına denktir ve $\varphi^n(O) = O$ olur. $\varphi^n - 1$ dönüşümü, değişmeli bir gruba giden iki homomorfizmanın farkı olarak bir homomorfizmadır.
:::

Demek ki $E(\mathbb{F}_q)$, $\varphi$'nin sabit noktalarının kümesidir ve $\mathbb{F}_{q^2}$ üzerindeki noktalar $\varphi^2$'nin sabit bıraktığı noktalardır. $\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisini alın. $\mathbb{F}_{25}$ üzerinde doğrudan sayım 27 nokta verir. Bunların dokuzunu $\varphi$ sabit bırakır; kalan 18 nokta ikişer ikişer yer değiştirir, çünkü $\varphi^2$, $E(\mathbb{F}_{25})$ üzerinde birim dönüşümdür (@fig:ecff-frobenius).

::: figure fig:ecff-frobenius {fig=t4-ecff-frobenius width=0.85}
$\mathbb{F}_{25} = \mathbb{F}_5(t)$ ve $t^2 = 2$ olmak üzere, $\mathbb{F}_{25}$ üzerinde $y^2 = x^3 + x + 1$ eğrisinin 27 noktası. Üst satır: $\varphi$'nin sabit bıraktığı, $O$ dâhil $E(\mathbb{F}_5)$'in 9 noktası. Altta: diğer 18 nokta 9 çift hâlinde ve oklar, $\varphi$'nin her çiftin iki noktasının yerini değiştirdiğini gösterir.
:::

## İz

::: definition def:ecff-trace (Frobenius izi)
$E$, $\mathbb{F}_q$ üzerinde bir eliptik eğri olsun. $E$'nin **Frobenius izi** (trace of Frobenius) şu tam sayıdır:
$$ a = q + 1 - \#E(\mathbb{F}_q) . $$
$q = p$ asal ise bunu $a_p$ diye de yazarız.
:::

Ad, @lem:ecff-char-poly sonucundan gelir: $\varphi$, $\varphi^2 - a\varphi + q = 0$ eşitliğini sağlar. $p \nmid n$ için $E[n]$ üzerinde, ki bu rankı 2 olan serbest bir $\mathbb{Z}/n$-modülüdür (@prop:ecff-degree (d)), $\varphi$, $n$ modülünde izi $a$ olan bir $2 \times 2$ matrisle etki eder [@silverman2009, Kısım V.2]. $\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisinin izi $a_5 = 6 - 9 = -3$ olur.

## Endomorfizmalar

$\varphi$ dönüşümü bir ailenin üyesidir. Bu bölümde $E$'nin bir *endomorfizması*, koordinatları katsayıları $\overline{\mathbb{F}}_q$ içinde olan $x$ ve $y$ rasyonel fonksiyonlarıyla verilen bir $\psi : E(\overline{\mathbb{F}}_q) \to E(\overline{\mathbb{F}}_q)$ homomorfizmasıdır. Örnekler: $\varphi$, sıfır dönüşümü ve $m \in \mathbb{Z}$ için $[m] : P \mapsto mP$ çarpma dönüşümü. @prop:glaw-formulas içindeki formüller, endomorfizmaların toplamlarının ve bileşkelerinin yine endomorfizma olduğunu gösterir. Böylece endomorfizmalar, değerlerin toplanması ve bileşkenin çarpım olmasıyla bir halka oluşturur. Bölüm 9 bu halkayı inceler. $[m]$ yerine $m$ ve $\psi \circ \chi$ bileşkesi yerine $\psi\chi$ yazarız. O zaman $\varphi^n - 1$ bir endomorfizmadır ve çekirdeği $E(\mathbb{F}_{q^n})$'dir.

::: check chk:ecff-frobenius
1. Her $m$ tam sayısı için $\varphi$ ile $[m]$'nin sıra değiştirdiğini gösterin.
2. $(x, y) \mapsto (x^2, y^2)$, $\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisini kendi içine dönüştüren bir dönüşüm müdür?
3. $y^2 = x^3 - x$ eğrisinin $\mathbb{F}_7$ üzerinde 8 noktası vardır. Frobenius izini bulun.
:::
