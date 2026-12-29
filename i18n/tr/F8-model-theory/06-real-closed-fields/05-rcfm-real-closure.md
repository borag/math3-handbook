---
title: "Gerçek kapanış"
source: content/F8-model-theory/06-real-closed-fields/05-rcfm-real-closure.md
source_hash: "f717d65a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her cisim cebirsel kapalı bir cismin içindedir ve bunların en küçüğü izomorfizma farkıyla tektir. Sıralı bir cisim için bunun benzeri, onun üzerinde cebirsel olan ve sıralamasını genişleten gerçek kapalı bir cisimdir. Bu kısım böyle bir cismin var olduğunu ve güçlü bir anlamda tek olduğunu ispatlar: böyle iki cisim arasında, cisim üzerinde tam olarak bir izomorfizma vardır. Kısım 6.6'daki Tarski teoremi buna dayanır.

::: definition def:rcfm-real-closure (Gerçek kapanış)
$(K, <)$ sıralı bir cisim olsun. $K$ üzerinde cebirsel olan ve sıralaması $K$'nin sıralamasını genişleten bir $R \supseteq K$ gerçek kapalı cismine $(K, <)$'nin bir **gerçek kapanış**ı (real closure) denir.
:::

## Varlık

::: theorem thm:rcfm-real-closure (Gerçek kapanışın varlığı ve tekliği)
$(K, <)$ sıralı bir cisim olsun.

1. $(K, <)$'nin bir gerçek kapanışı vardır.
2. $R$ ve $R'$, $(K, <)$'nin gerçek kapanışları ise $K$ üzerinde birim dönüşüm olan tam olarak bir $\varphi : R \to R'$ cisim izomorfizması vardır. Bu izomorfizma sıralamayı korur.
:::

::: proof
1. $C$, $K$'nin bir cebirsel kapanışı olsun (@thm:aclo-existence). $a > 0$ olan her $a \in K$ için $x^2 - a$'nın $C$ içindeki bir $\sqrt{a}$ kökünü seçin ve $L \subseteq C$, $K$ ile bu köklerin ürettiği cisim olsun. Şu iddiayı gösteririz: $a_1, \dots, a_n \in K$, $> 0$ ise ve $b_1, \dots, b_n \in L$'nin hepsi birden $0$ değilse $\sum_i a_i b_i^2 \neq 0$ olur.

$b_i$ elemanları, $K$ içinde $d_j > 0$ olmak üzere bir $F_m = K(\sqrt{d_1}, \dots, \sqrt{d_m})$ cismindedir. $m$ üzerinde tümevarım yaparız. $m = 0$ için toplam $K$ içinde $> 0$'dır. $F = F_{m-1}$ ve $d = d_m$ olsun ve $\sqrt{d} \notin F$ olduğunu varsayalım, çünkü aksi hâlde $F_m = F$ olur. O zaman her $b_i = u_i + v_i \sqrt{d}$'dir; burada $u_i, v_i \in F$'dir ve hepsi birden $0$ değildir. $\sum_i a_i b_i^2$'nin $\sqrt{d}$ içermeyen kısmı şudur:
$$ \sum_i a_i u_i^2 + \sum_i (a_i d) \, v_i^2 , $$
ve $K$ içinde $a_i d > 0$'dır. Tümevarımla bu $0$ değildir, dolayısıyla $\sum_i a_i b_i^2 \neq 0$ olur.

$L$ içinde $-1 = c_1^2 + \dots + c_k^2$ olsaydı $1 \cdot 1^2 + 1 \cdot c_1^2 + \dots + 1 \cdot c_k^2 = 0$ olurdu ve bu iddiayla çelişirdi. Demek ki $L$ biçimsel olarak gerçektir. Böylece $L \subseteq F \subseteq C$ olan biçimsel olarak gerçek $F$ cisimlerinin kümesi boş değildir. Böyle cisimlerin bir zincirinin birleşimi yine böyle bir cisimdir, dolayısıyla Zorn lemması (@thm:cho-zorn) gereğince maksimal bir $R$ vardır. $R''$, $R$'nin biçimsel olarak gerçek bir cebirsel genişlemesi olsun. @thm:aclo-uniqueness teoreminin 1. maddesi gereğince $R''$'nün $C$ içine $R$ üzerinde bir gömmesi vardır ve görüntüsü, $R$ ile $C$ arasında biçimsel olarak gerçek bir cisimdir. Maksimallik gereğince $R'' = R$ olur. Demek ki $R$ gerçek kapalıdır ve $K$ üzerinde cebirseldir. $a \in K$ ve $a > 0$ ise $a = (\sqrt{a})^2$, $R$ içinde bir karedir, dolayısıyla @cor:rcfm-intermediate gereğince $R$'nin sıralamasında $a > 0$ olur.

2. $\alpha \in R$ olsun ve $f$, onun $K$ üzerindeki minimal polinomu olsun. $f$'nin $R$ içinde sonlu sayıda kökü vardır ve $\alpha$, bir $j$ için artan sırada bunların $j$'incisidir. @cor:rcfm-sturm-line sonucunun 2. maddesi gereğince $f$ polinomunun $R'$ içindeki kök sayısı, $R$ içindeki kök sayısına eşittir. $\varphi(\alpha)$, $f$'nin $R'$ içindeki $j$'inci kökü olsun. Her $\beta \in R'$, $K$ üzerinde cebirseldir ve bu yolla tam olarak bir $\alpha$'dan ortaya çıkar, dolayısıyla $\varphi$ birebir ve örtendir. $c \in K$ için $f = x - c$ ve $\varphi(c) = c$'dir.

$\alpha, \beta \in R$ olsun. $p$, $\alpha$, $\beta$, $\alpha + \beta$ ve $\alpha \beta$'nın farklı minimal polinomlarının çarpımı olsun. $a_1 < \dots < a_n$, $p$'nin $R$ içindeki kökleri olsun. Şu
$$ F = K\bigl(a_1, \dots, a_n, \sqrt{a_2 - a_1}, \dots, \sqrt{a_n - a_{n-1}}\bigr) \subseteq R $$
cismi $K$ üzerinde sonludur ve $a_{l+1} - a_l > 0$ olduğundan karekökler $R$ içinde vardır. $0$ karakteristiğinde ilkel eleman teoremi (@thm:sepn-primitive-element) $F = K(\gamma)$ verir. $h$, $\gamma$'nın minimal polinomu olsun. $R$ içinde bir kökü vardır, dolayısıyla yine @cor:rcfm-sturm-line gereğince $R'$ içinde bir $\gamma'$ kökü vardır. Demek ki $K$ üzerinde $\psi(\gamma) = \gamma'$ olan bir $\psi : F \to R'$ gömmesi vardır.

$\psi$ gömmesi $p$'nin köklerini $p$'nin köklerine gönderir ve şu geçerlidir:
$$ \psi(a_{l+1}) - \psi(a_l) = \psi\bigl(\sqrt{a_{l+1} - a_l}\bigr)^2 > 0 . $$
Demek ki $\psi(a_1) < \dots < \psi(a_n)$, $p$'nin $R'$ içindeki $n$ köküdür. $p$ polinomunun $R'$ içinde tam olarak $n$ kökü vardır, dolayısıyla bunlar köklerin hepsidir ve $l$'inci kök $l$'inci köke gider. $f$, $p$'nin bir çarpanı olsun. Onun $R$ içindeki kökleri $a_l$'lerden bazılarıdır, $\psi$ dönüşümü bunların sırasını korur ve $f$'nin $R'$ içindeki kök sayısı, $R$ içindeki kök sayısına eşittir. Demek ki $f$'nin $R$ içindeki $j$'inci kökü, $f$'nin $R'$ içindeki $j$'inci köküne gider. Buradan $\psi$, $\alpha$, $\beta$, $\alpha + \beta$ ve $\alpha \beta$ üzerinde $\varphi$ ile aynıdır. $\psi$ bir halka homomorfizması olduğundan $\varphi(\alpha + \beta) = \varphi(\alpha) + \varphi(\beta)$ ve $\varphi(\alpha \beta) = \varphi(\alpha) \varphi(\beta)$ olur. $\alpha < \beta$ ise $\varphi(\alpha) = \psi(\alpha) < \psi(\beta) = \varphi(\beta)$ olur. Demek ki $\varphi$, $K$ üzerinde sıralamayı koruyan bir izomorfizmadır.

$\theta : R \to R'$, $K$ üzerinde herhangi bir izomorfizma olsun. @cor:rcfm-intermediate gereğince sıralamayı korur ve $f$'nin $R$ içindeki köklerini $R'$ içindekilere gönderir. Demek ki $j$'inci kökü $j$'inci köke gönderir ve $\theta = \varphi$ olur.
:::

Özel olarak $(K, <)$'nin bir gerçek kapanışının, $K$ üzerinde birim dönüşümden başka otomorfizması yoktur. Cebirsel kapanış için bu yanlıştır: karmaşık eşlenik alma, $\mathbb{Q}$'nun $\mathbb{C}$ içindeki cebirsel kapanışının bir otomorfizmasıdır.

@fig:rcfm-closure iki gerçek kapanışı ve aralarındaki izomorfizmayı gösterir.

::: figure fig:rcfm-closure {fig=f8-rcfm-closure width=0.72}
Sıralı bir $K$ cismi ve iki gerçek kapanışı $R$ ile $R'$. İkisi de $K$ üzerinde cebirseldir ve onları $K$ üzerinde tam olarak bir $\varphi$ izomorfizması bağlar. Bu izomorfizma, $K$ üzerindeki her polinomun $j$'inci kökünü $j$'inci köke gönderir. $K$'nin cebirsel kapanışı ikisini de içerir ve gösterilmemiştir.
:::

## Sıralama önemlidir

::: example ex:rcfm-two-closures (Bir cismin iki gerçek kapanışı)
$K = \mathbb{Q}(\sqrt{2})$, @ex:rcfm-two-orders örneğindeki $<_1$ ve $<_2$ sıralamalarıyla alınsın. $R_1$ ve $R_2$, $(K, <_1)$ ve $(K, <_2)$'nin gerçek kapanışları olsun. Cisim olarak izomorfturlar: ikisi de $\mathbb{Q}$'nun gerçek kapanışıdır, dolayısıyla teoremin $\mathbb{Q}$ için 2. maddesi bir izomorfizma verir. Ama hiçbir $\theta : R_1 \to R_2$ izomorfizması $K$ üzerinde birim dönüşüm değildir. $\sqrt{2} >_1 0$ olduğundan $\gamma^2 = \sqrt{2}$ olan bir $\gamma \in R_1$ vardır. O zaman $R_2$ içinde $\theta(\gamma)^2 = \sqrt{2}$, dolayısıyla $\sqrt{2} >_2 0$ olurdu ve bu yanlıştır.
:::

$\mathbb{Q}$'nun gerçek kapanışı, gerçek cebirsel sayıların cismidir. Bu, $K = \mathbb{Q}$ ve $\mathbb{R}$ cismi alınarak bir sonraki sonuçtan çıkar.

::: corollary cor:rcfm-algebraic-part (Gerçek kapalı bir cismin cebirsel kısmı)
$R$ gerçek kapalı ve $K \subseteq R$, $R$'nin sıralamasını taşıyan bir alt cisim olsun. O zaman $R$'nin $K$ üzerinde cebirsel olan elemanlarının $K^{\mathrm{a}}$ kümesi $K$'nin bir gerçek kapanışıdır.
:::

::: proof
$K^{\mathrm{a}}$ kümesi $K$ üzerinde cebirsel olan bir cisimdir ve $R$ biçimsel olarak gerçek olduğundan o da biçimsel olarak gerçektir. @thm:rcfm-equivalents teoreminin 2. koşulunu doğrularız. $a \in K^{\mathrm{a}}$ olsun. $a$ ile $-a$'dan biri, $b \in R$ olmak üzere bir $b^2$ karesidir ve $b$, $K^{\mathrm{a}}$ üzerinde, dolayısıyla $K$ üzerinde cebirseldir; demek ki $b \in K^{\mathrm{a}}$ olur. $K^{\mathrm{a}}$ üzerinde derecesi tek sayı olan bir polinomun $R$ içinde bir kökü vardır ve aynı akıl yürütme onun $K^{\mathrm{a}}$ içinde olduğunu gösterir. $K^{\mathrm{a}}$'nın sıralaması $R$'ninkidir, dolayısıyla $K$'nin sıralamasını genişletir.
:::

::: check chk:rcfm-real-closure

1. $R$, $\mathbb{Q}$'nun bir gerçek kapanışı, $\varphi$ de gerçek cebirsel sayıların cisminden $R$'ye giden izomorfizma olsun. $\varphi(\sqrt{2}) + \varphi(\sqrt{3})$'ün $x^4 - 10 x^2 + 1$'in $R$ içindeki en büyük kökü olduğunu gösterin.
2. Varlık ispatı, Zorn lemmasını kullanmadan önce pozitif elemanların kareköklerini neden gerektirir? $<_2$ sıralamasıyla $\mathbb{Q}(\sqrt{2})$ için ne yanlış gidebilirdi?
3. $\mathbb{R}$'nin birim dönüşümden başka otomorfizması olmadığını gösterin.
:::
