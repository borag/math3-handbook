---
title: Tam problemler
source: content/D14-computational-complexity/04-polynomial-hierarchy/03-phie-complete.md
source_hash: "ea2c46cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hiyerarşinin her düzeyinin bir tam problemi vardır: formülün önünde o düzeyin niceleyicileri bulunan sağlanabilirlik. Değişkenleri $X_1, \dots, X_k$ *blokları* hâlinde verilen bir formül şu biçimdedir:
$$ \exists X_1 \, \forall X_2 \, \exists X_3 \cdots \mathsf{Q} X_k \; \varphi , $$ {#eq:phie-blocks}
burada bloklar ayrık değişken listeleridir, $\varphi$ formülünün her değişkeni bir bloktadır ve $\exists X_i$, “$X_i$ içindeki her değişken için bir değer vardır” demektir. Bir blok boş olabilir. Böyle bir formül, bir bloğun niceleyicileri birlikte yazılmış bir $\mathrm{TQBF}$ formülüdür (@sec:spcx-tqbf).

::: definition def:phie-sigma-sat (k bloklu sağlanabilirlik) {lean="none: Mathlib has no classes defined by time"}
$k \geq 1$ olsun. $\Sigma_k\mathrm{SAT}$ kümesi, $k$ bloklu doğru @eq:phie-blocks formüllerinin kodlarından oluşur. Burada $\varphi$, son niceleyici $\mathsf{Q}$ eğer $\exists$ ise konjonktif normal biçimdedir, $\mathsf{Q}$ eğer $\forall$ ise disjonktif normal biçimdedir. $\Pi_k\mathrm{SAT}$ kümesi aynı yolla, niceleyiciler $\forall$ ile başlayacak şekilde ve son niceleyici için aynı kuralla tanımlanır.
:::

Bunlar [[quantified-sat-level|**$k$ niceleyici bloklu sağlanabilirlik**]] (satisfiability with k blocks of quantifiers) problemleridir. Disjonktif normal biçimdeki bir formül, *terimlerin* bir tikel evetlemesidir ve bir terim, literallerin bir tümel evetlemesidir. Bir formülün kodu önce blokları, sonra tümceleri ya da terimleri sıralar. Kod olmayan bir kelime ise bu iki kümenin hiçbirinde değildir. Demek ki $\Sigma_1\mathrm{SAT}$, farklı bir kodla $\mathrm{SAT}$ kümesidir.

::: example ex:phie-exists-forall (İki bloklu bir formül)
$\exists x \, \forall y \, (x \vee y)$ formülünü alın. Son niceleyici $\forall$ niceleyicisidir ve $x \vee y$, iki terimi $x$ ve $y$ olan disjonktif normal biçimdedir. $x = 1$ için $x$ terimi, $y$'nin her iki değeri için de doğrudur. Demek ki formül doğrudur ve kodu $\Sigma_2\mathrm{SAT}$ kümesindedir.
:::

Normal biçim son niceleyiciye uymalıdır. Bu niceleyici $\exists$ ise ve $\varphi$ disjonktif normal biçimdeyse, bir makine $\exists X_k \, \varphi$ formülüne terim terim, polinom zamanda karar verir. O zaman problem bir düzey aşağıdadır. Aynısı $\forall$ ve konjonktif normal biçim için de geçerlidir.

::: theorem thm:phie-sigma-sat (k bloklu sağlanabilirlik tamdır) {lean="none: Mathlib has no classes defined by time"}
$k \geq 1$ olsun. $\leq_p$ altında $\Sigma_k\mathrm{SAT}$ kümesi $\Sigma_k^p$ için tamdır, $\Pi_k\mathrm{SAT}$ kümesi de $\Pi_k^p$ için tamdır.
:::

Fikir şudur: matrisin çalışmasını betimleyen değişkenler son bloğa girer.

::: proof
*Küme sınıftadır.* $y_i$ kelimesi, $X_i$ içindeki değişkenlerin değerleri olsun. O zaman kod ancak ve ancak @eq:phie-sigma, “kelime bir koddur ve $\varphi$ bu değerler için doğrudur” matrisiyle geçerli ise $\Sigma_k\mathrm{SAT}$ kümesindedir. Bir makine bir formülün değerini polinom zamanda hesaplar, bu yüzden @prop:phie-rules, Madde 1 gereğince $\Sigma_k\mathrm{SAT} \in \Sigma_k^p$ olur.

*Tek $k$ için zorluk.* $A \in \Sigma_k^p$ olsun; polinomu $q$, matrisi $D$ olsun. Deterministik bir makine, bir $c$ sabiti için $T(m) = m^c + c$ olmak üzere, $D$ kümesine $c \, T$ zamanda karar verir. Bu $T$, @prop:tihi-constructible ispatındaki gibi zaman kurulabilirdir ve deterministik bir makine, $\delta_0 = \delta_1$ olan nondeterministik bir makinedir. $n = |x|$ olmak üzere, $\langle x, y_1 \cdots y_k \rangle$ kelimesinin $m = 2n + 2 + k \, q(n)$ uzunluğu için @thm:npcr-short-cook-levin içindeki $\Phi_m$ formülünü alın. Bu kelimenin ilk $2n + 2$ harfi yalnızca $x$'e bağlıdır. $\psi_x$, ilk $2n + 2$ tane $z$ değişkenini bu harflere sabitleyen, tek literalli $2n + 2$ tümceyle birlikte $\Phi_m$ olsun. $Y_i$, $y_i$ kelimesinin harflerine karşılık gelen $q(n)$ tane $z$ değişkeninin listesi olsun, $Z$ de $\Phi_m$ formülünün bütün diğer değişkenlerinin listesi olsun. @thm:npcr-short-cook-levin, Madde 1 gereğince, $Y_1, \dots, Y_k$ listelerinin her değeri için şu geçerlidir:
$$ \langle x, y_1 \cdots y_k \rangle \in D \iff \exists Z \; \psi_x(Y_1, \dots, Y_k, Z) . $$
Tek $k$ için @eq:phie-sigma içindeki son niceleyici $\exists$ niceleyicisidir. Demek ki $x \in A$ ancak ve ancak $\exists Y_1 \, \forall Y_2 \cdots \exists (Y_k, Z) \; \psi_x$ doğru ise geçerlidir. Bu formülün $k$ bloğu vardır ve $\psi_x$ konjonktif normal biçimdedir. @thm:npcr-short-cook-levin, Madde 2 gereğince bir makine bu formülü $T(m)$'ye göre, dolayısıyla $n$'ye göre polinom zamanda hesaplar.

*Çift $k$ için zorluk.* Şimdi son niceleyici $\forall$ niceleyicisidir. $\overline{D}$ tümleyeni $\mathrm{P}$ sınıfındadır ve $\overline{D}$ için yapılan kurma, konjonktif normal biçimde olan ve şunu sağlayan bir $\overline{\psi}_x$ formülü verir:
$$ \langle x, y_1 \cdots y_k \rangle \in D \iff \neg \exists Z \; \overline{\psi}_x \iff \forall Z \; \neg \overline{\psi}_x . $$
De Morgan yasaları gereğince $\neg \overline{\psi}_x$, disjonktif normal biçimde bir formüldür: her tümce bir terime dönüşür. Demek ki $x \in A$ ancak ve ancak $\exists Y_1 \, \forall Y_2 \cdots \forall (Y_k, Z) \; \neg \overline{\psi}_x$ doğru ise geçerlidir ve bu, $\Sigma_k\mathrm{SAT}$ için bir formüldür.

*$\Pi_k^p$ sınıfları.* $A \in \Pi_k^p$ ise $\overline{A} \in \Sigma_k^p$ kümesinin $\Sigma_k\mathrm{SAT}$ kümesine bir indirgemesi vardır. Her formülün değillemesini alın: bütün niceleyiciler değişir ve normal biçim, son niceleyici için olan kuralın istediği gibi değişir. Demek ki $A \leq_p \Pi_k\mathrm{SAT}$ olur. Aynı yolla $\Pi_k\mathrm{SAT} \in \Pi_k^p$ olur.
:::

İspat bu biçimiyle görelileşmez, çünkü formül kâhinsiz bir makineyi betimler.

## Hiyerarşinin bir tam problemi olduğunda

::: corollary cor:phie-complete-collapse (Bir tam problem hiyerarşiyi durdurur) {lean="none: Mathlib has no classes defined by time"}
Bir küme $\leq_p$ altında $\mathrm{PH}$ için tam ise, en az bir $k$ için $\mathrm{PH} = \Sigma_k^p$ olur.
:::

::: proof
$C$ tam olsun. $C \in \mathrm{PH}$ olduğundan, $C \in \Sigma_k^p$ olacak şekilde bir $k$ vardır. $\mathrm{PH}$ sınıfının her kümesi $C$'ye indirgenir, bu yüzden @prop:phie-rules, Madde 4 gereğince $\Sigma_k^p$ sınıfındadır. Demek ki $\mathrm{PH} = \Sigma_k^p$ olur.
:::

$\mathrm{TQBF}$ kümesi $\mathrm{PSPACE}$ için tamdır (@thm:spcx-tqbf). Demek ki $\mathrm{PH} = \mathrm{PSPACE}$ olsaydı hiyerarşi dururdu (@exr:phie-ph-pspace-collapse).

## Düzey 2'de bir problem

::: theorem thm:phie-umans (Umans) {lean="none: Mathlib has no classes defined by time"}
Disjonktif normal biçimde bir $\varphi$ formülü ve bir $k$ sayısı veriliyor. Disjonktif normal biçimde olan ve içinde literallerin en çok $k$ kez geçtiği denk bir formül var mıdır? Bu problem $\leq_p$ altında $\Sigma_2^p$ için tamdır.
:::

Bu teorem ispatsız verilmiştir (@umans2001). Problem $\Sigma_2^p$ sınıfındadır: bu biçimde olan ve $\varphi$'den uzun olmayan öyle bir $\psi$ formülü vardır ki bütün atamalar için $\psi$ ve $\varphi$ aynı değeri alır.

::: check chk:phie-complete
1. $\forall x \, \exists y \, \big( (x \vee y) \wedge (\neg x \vee \neg y) \big)$ formülü $\Pi_2\mathrm{SAT}$ kümesinde midir? Normal biçimi ve değeri kontrol edin.
2. @thm:phie-sigma-sat ispatında $k = 3$ için, matrisin çalışmasını betimleyen değişkenler hangi bloğa girer?
3. Sonuç, tam kümenin bir $\Sigma_k^p$ sınıfında bulunmasına neden ihtiyaç duyar ve ispat bunu nerede kullanır?
:::
