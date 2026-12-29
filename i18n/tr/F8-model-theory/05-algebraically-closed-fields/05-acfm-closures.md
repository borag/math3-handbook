---
title: "Bir kümenin belirlediği şeyler"
source: content/F8-model-theory/05-algebraically-closed-fields/05-acfm-closures.md
source_hash: "b99c25cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1, bir yapıdaki bir $A$ kümesinin $\operatorname{dcl}(A)$ tanımlanabilir kapanışını ve $\operatorname{acl}(A)$ cebirsel kapanışını tanımladı (@def:mstr-closure); @ex:mstr-closure-field ise cebirsel kapalı cisimlerde $\operatorname{acl}(A)$'yı hesaplamayı vadetti. Bu kısım iki kapanışı da hesaplar. Cevap cisim teorisindedir: $\operatorname{acl}$ cisimlerin cebirsel kapanışıdır, $\operatorname{dcl}$ ise $A$'nın ürettiği cisim ile, $p$ karakteristiğinde, buna eklenen bazı $p$. dereceden köklerdir.

Bu kısımda $K$ cebirsel kapalı bir cisim, $A \subseteq K$ ve $k$, $K$'nin $A$ tarafından üretilen alt cismidir. $k$'nin her elemanı, tam sayı katsayılı $u$ ve $v$ polinomları ile $A$ içinde $v(a) \neq 0$ olan bir $a$ sıralısı için $u(a) / v(a)$'dır. Bu eleman $v(a) x = u(a)$ olan tek $x$'tir, dolayısıyla $k \subseteq \operatorname{dcl}(A)$ olur.

$p > 0$ karakteristiğinde bir $e \geq 0$ için $b^{p^e} \in k$ ise $b$ elemanı $k$ üzerinde *saf ayrılamaz*dır. $0$ karakteristiğinde bu, $b \in k$ demektir.

::: theorem thm:acfm-closure (Cebirsel kapalı bir cisimde kapanışlar)
$K$ cebirsel kapalı bir cisim, $A \subseteq K$ ve $k$, $A$'nın ürettiği alt cisim olsun.

1. $\operatorname{acl}(A)$, $K$'nin $k$ üzerinde cebirsel olan elemanlarının kümesidir. $k$'nin bir cebirsel kapanışıdır.
2. $\operatorname{dcl}(A)$, $K$'nin $k$ üzerinde saf ayrılamaz olan elemanlarının kümesidir. $0$ karakteristiğinde bu $k$'dir.
3. $\operatorname{dcl}(A)$ mükemmel bir cisimdir. $k$ mükemmel ise $\operatorname{dcl}(A) = k$ olur.
:::

::: proof
1. $b$, $k$ üzerinde cebirsel olsun. $k$ üzerinde $b$'yi kök alan sıfırdan farklı bir polinomu, katsayılarının paydalarının çarpımıyla çarpın. $H$ tam sayı katsayılı bir polinom, $a$, $A$ içinde ve $H(x, a)$, $x$'in sıfırdan farklı bir polinomu olmak üzere $H(x, a)$ elde ederiz. $H(x, a) = 0$ formülünün sonlu sayıda çözümü vardır (@prop:idom-roots) ve $b$ bunlardan biridir. Demek ki $b \in \operatorname{acl}(A)$ olur.

$b$, $k$ üzerinde aşkın olsun ve $\varphi(x, a)$, $A$ üzerinde $b$'yi çözüm olarak alan bir formül olsun. @thm:acfm-elimination ve @thm:acfm-projection gereğince $\varphi(x, a)$, $\{f_1 = \dots = f_r = 0, \ g \neq 0\}$ kümelerinin sonlu bir birleşimini tanımlar; burada artık $f_i$'lerin ve $g$'nin katsayıları $k$ içindedir. $b$ noktası bunlardan birindedir. $b$ aşkın olduğundan $f_i(b) = 0$, $f_i = 0$ olmasını zorlar. Demek ki bu küme $g \neq 0$ olmak üzere $\{g \neq 0\}$'dır ve sonsuzdur. O hâlde $b$, $A$ üzerinde tanımlanabilir hiçbir sonlu kümede değildir ve $b \notin \operatorname{acl}(A)$ olur.

$K$'nin $k$ üzerinde cebirsel olan elemanlarının kümesi, @prop:aclo-qbar-closed gereğince cebirsel kapalı bir cisimdir ve $k$ üzerinde cebirseldir. Demek ki $k$'nin bir cebirsel kapanışıdır.

2. $b^{p^e} = c \in k$ olsun. $p$. kuvvet toplamsal olduğundan (@prop:idom-frobenius-hom) $K[x]$ içinde $x^{p^e} - c = (x - b)^{p^e}$ olur. Demek ki $b$, $x^{p^e} - c$'nin tek köküdür. $c = u(a)/v(a)$ yazın. O zaman $v(a) x^{p^e} = u(a)$, $\{b\}$'yi tanımlar ve $b \in \operatorname{dcl}(A)$ olur.

Tersine, $\varphi(x, a)$, $\{b\}$'yi tanımlasın. 1. madde gereğince $b$, $k$ üzerinde cebirseldir. $m$, $b$'nin $k$ üzerindeki minimal polinomu, $b'$ de $m$'nin $K$ içindeki bir kökü olsun. @thm:splf-extension gereğince $k$'nin her elemanını sabit bırakan ve $\tau(b) = b'$ olan bir $\tau \colon k(b) \to k(b')$ cisim izomorfizması vardır. Bu, her niceleyicisiz formülün doğruluğunu korur. @thm:acfm-elimination gereğince her formül $\operatorname{ACF}$ içinde niceleyicisiz bir formüle denktir, dolayısıyla $\tau$, $K$'den $K$'ye bir kısmi elemanter dönüşümdür (@def:mstr-partial-elementary). $K \models \varphi(b, a)$'dan $K \models \varphi(b', a)$ elde ederiz, dolayısıyla $b' = b$ olur.

Demek ki $b$, $m$'nin tek köküdür ve $K$ cebirsel kapalı olduğundan $n = \deg m$ ile $m = (x - b)^n$ olur. $0$ karakteristiğinde $x^{n - 1}$'in katsayısı $-n b \in k$'dir, dolayısıyla $b \in k$ olur. $p$ karakteristiğinde $p \nmid n'$ olmak üzere $n = p^e n'$ yazın. O zaman $m = (x^{p^e} - b^{p^e})^{n'}$'dür ve $x^{p^e (n' - 1)}$'in katsayısı $-n' b^{p^e} \in k$'dir. $k$ içinde $n' \neq 0$ olduğundan $b^{p^e} \in k$ olur.

3. $D = \operatorname{dcl}(A)$ olsun. $0$ karakteristiğinde $D = k$'dir ve @thm:sepn-perfect-fields gereğince $k$ mükemmeldir. Karakteristik $p$ olsun. $b^{p^e}$ ile $c^{p^f}$, $k$ içindeyse $g = \max(e, f)$ olsun. O zaman $(b + c)^{p^g}$, $(bc)^{p^g}$, $(-b)^{p^g}$ ve $b \neq 0$ için $(b^{-1})^{p^g}$, $k$ içindedir. Demek ki $D$ bir cisimdir. $d^{p^e} \in k$ olan bir $d \in D$ alın ve $r \in K$, $x^p - d$'nin bir kökü olsun. O zaman $r^{p^{e + 1}} = d^{p^e} \in k$'dir, dolayısıyla $r \in D$ olur. $D$'nin Frobenius dönüşümü örtendir ve @thm:sepn-perfect-fields gereğince $D$ mükemmeldir.

$k$ mükemmel olsun ve $b^{p^e} = c \in k$ olsun. $k$'nin Frobenius dönüşümü örtendir, dolayısıyla bir $r \in k$ için $c = r^{p^e}$ olur. $K$'nin $x \mapsto x^{p^e}$ dönüşümü birebirdir, çünkü bir halka homomorfizması olarak çekirdeği $0$'dır. Demek ki $b = r \in k$ olur.
:::

$D = \operatorname{dcl}(A)$ cismi, $k$'nin $K$ içindeki *mükemmel kapanışı*dır: $K$'nin $k$'yi içeren en küçük mükemmel alt cismi. Gerçekten de ispatın son paragrafı, $k$ yerine her $E \supseteq k$ mükemmel alt cismi için de işler ve $D \subseteq E$ verir. 3. madde gereğince sonlu bir cisim ve karakteristiği $0$ olan bir cisim kendi tanımlanabilir kapanışıdır. Kısım 5.9 bunu sonlu cisimler için kullanır. @fig:acfm-closures, $A \subseteq k \subseteq \operatorname{dcl}(A) \subseteq \operatorname{acl}(A) \subseteq K$ zincirini her basamakta bir elemanla gösterir.

::: figure fig:acfm-closures {fig=f8-acfm-closures width=0.95}
Karakteristiği $3$ olan cebirsel kapalı bir $K$ cisminde, $t$, $\mathbb{F}_3$ üzerinde aşkın olmak üzere $A = \{t\}$'nin kapanışları. $t$'nin küpkökü $\operatorname{dcl}(A)$ içindedir, $t$'nin bir karekökü yalnızca $\operatorname{acl}(A)$ içindedir ve $\mathbb{F}_3(t)$ üzerinde aşkın olan bir $s$ ikisinde de değildir. Resim büyüklükleri göstermez: dört cismin her biri sonsuzdur.
:::

::: example ex:acfm-closures (İki cisimde kapanışlar)
1. $\mathbb{C}$ içinde $\operatorname{dcl}(\emptyset) = \mathbb{Q}$'dur ve $\operatorname{acl}(\emptyset) = \overline{\mathbb{Q}}$ cebirsel sayılar cismidir. Bu, @ex:mstr-closure-field örneğini tamamlar.
2. $K$, $\mathbb{F}_3(t)$'nin bir cebirsel kapanışı ve $A = \{t\}$ olsun; o zaman $k = \mathbb{F}_3(t)$'dir. $x^3 - t$'nin $b$ kökü $\operatorname{dcl}(A)$ içindedir: $x^3 - t = (x - b)^3$ olduğundan bu tek köktür. $x^2 - t$'nin $\pm c$ kökleri, $3 \neq 2$ olduğundan farklıdır ve ikisi de $\operatorname{acl}(A)$ içindedir. $t$, $k$ içinde bir kare olmadığından $x^2 - t$ polinomu indirgenemezdir. $k$ üzerinde bir $k(c) \to k(-c)$ izomorfizması $c$'yi yerinden oynatır, dolayısıyla $c \notin \operatorname{dcl}(A)$ olur.
:::

2\. maddenin ispatı, ifadesinden fazlasını verir. $k$ üzerinde aynı indirgenemez polinomun iki kökü, $A$ üzerinde aynı formülleri sağlar. Demek ki $A$ üzerindeki formüller onları birbirinden ayırmaz ve $A$ üzerinde tanımlanan sonlu bir $X$ kümesi köklerden birini içeriyorsa hepsini içerir.

::: check chk:acfm-closures
1. $\mathbb{C}$ içinde $A = \{i\}$ olsun. $\operatorname{dcl}(A)$ ve $\operatorname{acl}(A)$ nedir?
2. $K$, $\mathbb{F}_2(t)$'nin bir cebirsel kapanışı ve $k = \mathbb{F}_2(t)$ olsun. $x^2 - t$'nin ve $x^2 + x + t$'nin hangi kökleri $\operatorname{dcl}(k)$ içindedir?
3. İki değişkenli bir $+$ fonksiyonu olan her yapıda $\operatorname{dcl}(A)$'nın $+$ altında kapalı olduğunu, teoremi kullanmadan gösterin.
:::
