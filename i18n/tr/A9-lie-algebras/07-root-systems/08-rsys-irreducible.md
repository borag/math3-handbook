---
title: "İndirgenemez kök sistemleri"
source: content/A9-lie-algebras/07-root-systems/08-rsys-irreducible.md
source_hash: "57d6b5e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A_1 \times A_1$'in resmi, birbirinden habersiz iki doğrudan oluşur. Öteki üç resim bu biçimde ayrılmaz.

## Ortogonal parçalar

::: definition def:rsys-irreducible (İndirgenemez kök sistemi)
Bir $\Phi$ kök sistemi, her $\alpha \in \Phi_1$ ve $\beta \in \Phi_2$ için $(\alpha, \beta) = 0$ olan, boş olmayan iki $\Phi_1$ ve $\Phi_2$ alt kümesinin birleşimi değilse ona **indirgenemez kök sistemi** (irreducible root system) denir. Aksi hâlde indirgenebilirdir.
:::

::: lean def:rsys-irreducible
:::

$(\alpha, \alpha) \neq 0$ olduğundan böyle iki alt kümenin ortak bir $\alpha$ elemanı yoktur. $E_i$, $\Phi_i$'nin germesi olsun. O zaman $E = E_1 \oplus E_2$'dir ve iki uzay birbirine ortogonaldir. $\Phi_2 \cap E_1$'deki bir kök kendisine ortogonal olurdu, dolayısıyla $\Phi \cap E_1 = \Phi_1$'dir. $\alpha, \beta \in \Phi_1$ için $s_\alpha(\beta)$ kökü $E_1$'dedir, dolayısıyla $\Phi_1$'dedir. Demek ki $\Phi_1$, $E_1$'de bir kök sistemidir ve aynı biçimde $\Phi_2$, $E_2$'de bir kök sistemidir. $\Phi$'ye, $\Phi_1$ ile $\Phi_2$'nin ortogonal birleşimi deriz. Aynı sözcükler ikiden çok parça için de geçerlidir.

Öteki yönde, $\Phi_1$ ve $\Phi_2$, $E_1$ ve $E_2$'de kök sistemleri olsun. O zaman $\Phi_1 \cup \Phi_2$, $E_1 \oplus E_2$ ortogonal toplamında bir kök sistemidir. Bir parçanın bir köküne göre yansıma öteki parçayı sabit bırakır ve yeni eşleme sayıları $0$'dır. Bu, $A_1 \times A_1$ adını açıklar.

::: proposition prop:rsys-decomposition (İndirgenemez parçalara ayrışım) {lean="none: Mathlib has no decomposition of a root system into irreducible parts"}
Her $\Phi$ kök sistemi, indirgenemez $\Phi_1, \dots, \Phi_m$ kök sistemlerinin ortogonal birleşimidir. $\Phi$'nin bu alt kümeleri sıraları farkıyla biriciktir.
:::

::: proof
$\alpha, \beta \in \Phi$ için, $k \geq 0$ ve $1 \leq i \leq k$ için $(\gamma_{i-1}, \gamma_i) \neq 0$ olan bir $\alpha = \gamma_0, \gamma_1, \dots, \gamma_k = \beta$ kökler zinciri varsa $\alpha \sim \beta$ yazın. Bu bir denklik bağıntısıdır. $\Phi_1, \dots, \Phi_m$ sınıfları olsun.

*Varlık.* Farklı sınıflardaki kökler ortogonaldir, çünkü yoksa bir zincir oluştururlardı. Demek ki $\Phi$, $\Phi_i$'lerin ortogonal birleşimidir ve her $\Phi_i$, kendi germesinde bir kök sistemidir. Boş olmayan, birbirine ortogonal alt kümelerle $\Phi_i = A \cup B$ olduğunu varsayın. Bir zincir $A$'daki bir kökten $B$'deki bir köke gider. Zincirin bütün üyeleri $\Phi_i$ sınıfındadır, dolayısıyla zincirde, birincisi $A$'da, ikincisi $B$'de olan iki komşu vardır. Bunlar ortogonaldir; bu bir çelişkidir.

*Biriciklik.* $\Phi$, indirgenemez $\Psi_1, \dots, \Psi_p$ kök sistemlerinin ortogonal birleşimi olsun. Bir zincirdeki iki komşu ortogonal değildir, dolayısıyla aynı $\Psi_j$'dedir. Demek ki zincirin tamamı tek bir $\Psi_j$'nin içindedir ve her $\Phi_i$ sınıfı tek bir $\Psi_j$'nin içindedir. Demek ki her $\Psi_j$, birbirine ortogonal olan sınıfların bir birleşimidir. $\Psi_j$ indirgenemez olduğundan yalnızca bir sınıftır. Demek ki $\{\Psi_1, \dots, \Psi_p\} = \{\Phi_1, \dots, \Phi_m\}$'dir.
:::

## Taban karar verir

Büyük bir kök sistemini test etmek için $\ell$ vektöre bakmak yeter.

::: proposition prop:rsys-irreducible-base (Bir tabandan indirgenemezlik) {lean="none: Mathlib does not state irreducibility of a root system in terms of a base"}
$\Delta$, $\Phi$'nin bir tabanı olsun. O zaman $\Phi$ ancak ve ancak $\Delta$, birbirine ortogonal olan, boş olmayan iki alt kümenin birleşimi ise indirgenebilirdir.
:::

::: proof
Önce $\Phi$'nin, $\Phi_1$ ile $\Phi_2$'nin ortogonal birleşimi olduğunu varsayın. $\Delta_i = \Delta \cap \Phi_i$ koyun. Bu kümeler birbirine ortogonaldir ve birleşimleri $\Delta$'dır. $\Delta_1$ boş olsaydı $\Delta \subseteq \Phi_2$ olurdu ve $\Phi_1$'deki bir kök, $E$ vektör uzayının $\Delta$ tabanına ortogonal olurdu. Demek ki $0$ olurdu; bu olanaksızdır. Demek ki $\Delta_1$ boş değildir ve aynı biçimde $\Delta_2$ boş değildir.

Şimdi boş olmayan, birbirine ortogonal alt kümelerle $\Delta = \Delta_1 \cup \Delta_2$ olduğunu varsayın ve $E_i$, $\Delta_i$'nin germesi olsun. Her kökün $E_1$'de ya da $E_2$'de olduğunu ileri süreriz. Bunu pozitif $\beta$ kökleri için göstermek yeter ve $\operatorname{ht}(\beta)$ üzerinden tümevarım kullanırız. Yükseklik $1$ ise kök basittir. Yükseklik daha büyük olsun. @prop:rsys-add-simple gereğince $\beta' \in \Phi^+$ ve $\alpha \in \Delta$ olmak üzere $\beta = \beta' + \alpha$'dır. Tümevarımla $\beta'$, $E_1$'de ya da $E_2$'dedir ve $\beta' \in E_1$ olduğunu varsayabiliriz. $\alpha \in \Delta_1$ ise $\beta \in E_1$'dir. $\alpha \in \Delta_2$ ise $(\beta', \alpha) = 0$'dır ve
$$ s_\alpha(\beta) = s_\alpha(\beta') + s_\alpha(\alpha) = \beta' - \alpha $$
bir köktür. Bunun $\alpha$'daki katsayısı $-1$'dir ve $\Delta_1$'in bir elemanında pozitif bir katsayısı vardır. Bu, (B2) ile çelişir, dolayısıyla bu durum ortaya çıkmaz. Bu, iddiayı ispatlar. Demek ki $\Phi$, $\Phi \cap E_1$ ile $\Phi \cap E_2$'nin birleşimidir. Bu kümeler birbirine ortogonaldir ve $\Delta_1$ ile $\Delta_2$'yi içerir, dolayısıyla boş değildir.
:::

Demek ki $A_2$, $B_2$ ve $G_2$, iki basit kökleri birbirine ortogonal olmadığından, indirgenemezdir.

## Basit cebirler

$\Phi$'nin parçaları Lie cebiri için ne anlama gelir?

::: theorem thm:rsys-simple-irreducible (Basit cebirler ve indirgenemez kök sistemleri)
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri, $H$ onun maksimal bir toral alt cebiri ve $\Phi$ kök sistemi olsun. O zaman $L$ ancak ve ancak $\Phi$ indirgenemez ise basittir.
:::

::: proof
$L$'nin ancak ve ancak $\Phi$ indirgenebilir ise basit olmadığını gösteririz. (R1) gereğince kökler vardır ve $[L_\alpha, L_{-\alpha}] \neq 0$'dır. Demek ki $L$ değişmeli değildir ve “basit değil”, $0$ ve $L$'den başka bir ideal olduğu anlamına gelir.

*$\Phi$'nin bir ayrılışı bir ideal verir.* $\Phi$, ikisi de boş olmayan $\Phi_1$ ile $\Phi_2$'nin ortogonal birleşimi olsun. $H_1$, $\alpha \in \Phi_1$ olan $t_\alpha$ elemanlarının (@cor:rtsp-form-on-h) germesi olsun ve şöyle koyun:
$$ I = H_1 \oplus \bigoplus_{\alpha \in \Phi_1} L_\alpha . $$ {#eq:rsys-ideal}
$I$'nın bir ideal olduğunu gösteririz. $L = H \oplus \bigoplus_{\beta \in \Phi} L_\beta$ olduğundan $I$'nın $H$ ile ve her $L_\beta$ ile parantezini almak yeter. $[H, H_1] = 0$ ve $[H, L_\alpha] \subseteq L_\alpha$'dır. $\beta \in \Phi$, $\alpha \in \Phi_1$ ve $x \in L_\beta$ için $[x, t_\alpha] = -\beta(t_\alpha)x = -(\beta, \alpha)x$'tir. Bu, $\beta \in \Phi_1$ ise $I$'dadır, $\beta \in \Phi_2$ ise $0$'dır. Geriye $[L_\beta, L_\alpha] \subseteq L_{\alpha + \beta}$ parantezleri kalır.

- $\beta \in \Phi_2$ ise $(\alpha + \beta, \alpha) = (\alpha, \alpha) \neq 0$ ve $(\alpha + \beta, \beta) = (\beta, \beta) \neq 0$'dır. Demek ki $\alpha + \beta$, $0$ değildir ve ne $\Phi_1$'e ne de $\Phi_2$'ye ortogonaldir. Demek ki bir kök değildir ve parantez $0$'dır.
- $\beta \in \Phi_1$ ve $\alpha + \beta$ bir kök ise $\alpha + \beta$, $\Phi_1$'in germesindedir. Demek ki $\Phi_1$'dedir ve parantez $I$'dadır.
- $\beta = -\alpha$ ise @lem:rtsp-root-facts gereğince parantez $\mathbb{C}t_\alpha \subseteq H_1$'dedir.
- $\beta \in \Phi_1$ ve $\alpha + \beta$ ne bir kök ne de $0$ ise parantez $0$'dır.

Demek ki $I$ bir idealdir. $\Phi_1$ boş olmadığından $0$ değildir. $\beta \in \Phi_2$ olan hiçbir $L_\beta$'yı içermediğinden $L$ değildir. Demek ki $L$ basit değildir.

*Bir ideal, $\Phi$'nin bir ayrılışını verir.* $I$, $L$'nin $I \neq 0$ ve $I \neq L$ olan bir ideali olsun ve $J = I^{\perp}$, Killing formu için ortogonal uzay olsun. @lem:kill-split gereğince $J$ bir idealdir, $L = I \oplus J$ ve $[I, J] = 0$'dır. Demek ki $J \neq 0$ ve $J \neq L$ de geçerlidir. $h \in H$ için $\operatorname{ad} h$ her iki ideali korur. @prop:rtsp-weight-decomposition önermesinin 2. maddesine göre $I$, $I \cap H$ ile $I \cap L_\alpha$ uzaylarının direkt toplamıdır ve aynısı $J$ için de geçerlidir. $L = I \oplus J$'de ağırlığı $\alpha$ olan parçaları karşılaştırır ve $L_\alpha = (I \cap L_\alpha) \oplus (J \cap L_\alpha)$ elde ederiz. $\dim L_\alpha = 1$ olduğundan $L_\alpha$ doğrusu $I$'nın ya da $J$'nin içindedir, ikisinin birden içinde değildir. $\Phi_I$ ve $\Phi_J$ bu iki kök kümesi olsun. O zaman $\Phi$ bunların ayrık birleşimidir.

*İki küme birbirine ortogonaldir.* $\alpha \in \Phi_I$ ve $\beta \in \Phi_J$ olsun. $L_\alpha \subseteq I$ ve $I$ bir ideal olduğundan $h_\alpha$ eş kökü $[L_\alpha, L_{-\alpha}] \subseteq I$'dadır. Demek ki $[h_\alpha, L_\beta] \subseteq [I, J] = 0$'dır. Ama $h_\alpha$, $L_\beta$ üzerinde $\beta(h_\alpha) = \langle\beta, \alpha\rangle$ olarak etki eder. Demek ki $(\beta, \alpha) = 0$'dır.

*İki küme boş değildir.* $\Phi_I$'nın boş olduğunu varsayın. O zaman $I \subseteq H$'dir ve her $L_\beta$, $J$'nin içindedir. $x \in I$ için, her $\beta \in \Phi$ için $\beta(x)L_\beta = [x, L_\beta] \subseteq [I, J] = 0$ elde ederiz. Kökler $H^*$'ı gerer, dolayısıyla $x = 0$ ve $I = 0$'dır; bu bir çelişkidir. Aynı biçimde $\Phi_J$ boş değildir. Demek ki $\Phi$ indirgenebilirdir.
:::

::: lean thm:rsys-simple-irreducible
:::

@eq:rsys-ideal ile verilen ideal, $L_\alpha$ ile birlikte $L_{-\alpha}$ ve $h_\alpha$'yı da içerir, dolayısıyla @thm:rtsp-sl2-of-root teoremindeki $S_\alpha \cong \mathfrak{sl}_2$ cebirinin tamamını içerir. Genel olarak $L$'nin basit idealleri $\Phi$'nin indirgenemez parçalarına karşılık gelir (@exr:rsys-simple-irreducible).

::: example ex:rsys-so4-reducible ($\mathfrak{so}_4$ ve $\mathfrak{sl}_3$)
$\mathfrak{so}_4$'ün dört kökü, indirgenebilir olan $A_1 \times A_1$'i oluşturur. İki parça, @ex:rtsp-so4 örneğinin $\mathfrak{sl}_2$'ye izomorf iki idealini verir. İspatı izleriz. $\Phi_1 = \{\pm(\varepsilon_1 - \varepsilon_2)\}$ ve $\Phi_2 = \{\pm(\varepsilon_1 + \varepsilon_2)\}$ olsun, $a_1 = E_{11} - E_{33}$ ve $a_2 = E_{22} - E_{44}$ koyun. @eq:rtsp-classical-coroots eşitliğinden $H_1$ uzayını $a_1 - a_2$ gerer. @prop:rtsp-classical-roots önermesinin kök vektörleriyle @eq:rsys-ideal, $\Phi_1$ için ve $\Phi_2$ için şunları verir:
$$ \begin{aligned} I &= \mathbb{C}(a_1 - a_2) \oplus \mathbb{C}(E_{12} - E_{43}) \oplus \mathbb{C}(E_{21} - E_{34}), \\ J &= \mathbb{C}(a_1 + a_2) \oplus \mathbb{C}(E_{14} - E_{23}) \oplus \mathbb{C}(E_{41} - E_{32}) . \end{aligned} $$
$\pm2\varepsilon_1$ ve $\pm2\varepsilon_2$ vektörleri kök değildir, dolayısıyla $I$'nın kök vektörleri $J$'ninkilerle değişmelidir. Ayrıca $\varepsilon_1 + \varepsilon_2$, $a_1 - a_2$'de $0$'dır ve $\varepsilon_1 - \varepsilon_2$, $a_1 + a_2$'de $0$'dır. Demek ki $[I, J] = 0$'dır. Killing formu $\operatorname{tr}(xy)$'nin bir katıdır ve bu, $x \in I$ ve $y \in J$ için $0$'dır. $L = I \oplus J$ olduğundan $J = I^{\perp}$ elde ederiz. Bu $I$'dan ispatın ikinci yarısı yeniden $\Phi_I = \Phi_1$ ve $\Phi_J = \Phi_2$'yi verir.

$A_2$ kök sistemi indirgenemezdir, dolayısıyla $\mathfrak{sl}_3$ basittir.
:::

::: pitfall pit:rsys-orthogonal-roots
Birbirine ortogonal iki kök, bir kök sistemini indirgenebilir yapmaz. $B_2$'de $\alpha_1$ basit kökü $\alpha_1 + 2\alpha_2$'ye ortogonaldir. $\alpha_1$, $\alpha_2$, $\alpha_1 + 2\alpha_2$ zinciri bunları birbirine bağlar.
:::

::: check chk:rsys-irreducible
1. Bir kök sistemi, $A_2$ ile $B_2$'nin ortogonal birleşimidir. Rankını, köklerinin sayısını ve odalarının sayısını bulun.
2. $10$ kökü olan ve rankı $2$ olan bir kök sistemi olabilir mi? $10$ kökü olan ve rankı $3$ olan bir kök sistemi olabilir mi?
3. $L$, $\dim H = 1$ olan yarı basit bir cebir olsun. $L$'nin basit olduğunu gösterin.
:::
