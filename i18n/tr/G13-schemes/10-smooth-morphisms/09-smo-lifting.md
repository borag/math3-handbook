---
title: "Kaldırma"
source: content/G13-schemes/10-smooth-morphisms/09-smo-lifting.md
source_hash: "9f13519d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kaldırmaların sayısı

$x^2 = 2$ denkleminin $7$ modülünde bir çözümü $3$, $49$ modülünde bir çözümü $10$, $343$ modülünde bir çözümü $108$'dir. Her biri kendinden önceki çözümü kaldırır. @sec:fpr-opening kısmındaki $x^2 + y^2 = 1$ çemberi için, $2$'den farklı bir $p$ asalı modülündeki her çözümün, $p^2$ modülündeki $p$ çözümden geldiğini bulmuştuk. Şimdi $p$ sayısının nereden geldiğini görüyoruz.

$A \to B$ ve $A \to R$ halkaların homomorfizmaları, $I \subseteq R$, $I^2 = 0$ olan bir ideal ve $\varphi : B \to R/I$, $A$-cebirlerinin bir homomorfizması olsun. $\varphi$'nin bir *kaldırması*, $I$ modülünde $\varphi$'yi veren bir $\psi : B \to R$ $A$-cebirleri homomorfizmasıdır. $I$ ideali $R/I$ üzerinde ve, $\varphi$ yoluyla, $B$ üzerinde bir modüldür.

::: lemma lem:smo-lifts (İki kaldırmanın farkı bir türetmedir) {lean="none: the proof is long and is left to a later pass"}
$\psi$, $\varphi$'nin bir kaldırması ise $\psi' \mapsto \psi' - \psi$, $\varphi$'nin bütün kaldırmalarının kümesinden $\operatorname{Der}_A(B, I) = \operatorname{Hom}_B(\Omega_{B/A}, I)$'ya bir birebir eşlemedir.
:::

::: proof
$\psi'$, $D = \psi' - \psi$'nin değerleri $I$'da olan bir $B \to R$ dönüşümü olsun. O zaman $I^2 = 0$ olduğundan
$$ \psi'(b)\psi'(b') - \psi(b)\psi(b') = \psi(b)D(b') + \psi(b')D(b) + D(b)D(b') = b\,D(b') + b'D(b) , $$
olur. Demek ki $\psi'$, ancak ve ancak $D$ çarpım kuralını sağlıyorsa çarpımsaldır. Aynı yolla $\psi'$, ancak ve ancak $D$ toplamsal ise toplamsaldır ve ancak ve ancak ayrıca $A$ üzerinde $D = 0$ ise $A$-cebirlerinin bir dönüşümüdür.
:::

$A = \mathbb{Z}$ üzerindeki çember için $R = \mathbb{Z}/p^2$ ve $I = (p) \cong \mathbb{F}_p$ alın. $p$ tek sayı ise $\Omega_{B/A} \otimes \mathbb{F}_p$ modülünün bir noktadaki boyutu $1$'dir. Demek ki bir kaldırma varsa $p$ kaldırma vardır ve aşağıdaki teorem gereğince böyle bir kaldırma vardır. $p = 2$ için boyut $2$'dir, çünkü $2x$ ve $2y$ türevlerinin ikisi de $0$'dır. Demek ki bir noktanın ya $4$ kaldırması vardır ya da hiç yoktur. Burada $2$ modülündeki iki noktanın her birinin $4$ kaldırması vardır; bu da $4$ modülündeki $8$ çözümü verir.

## Ölçüt

Şemaların dilinde $T = \operatorname{Spec} R$, $T_0 = \operatorname{Spec} R/I$'nın birinci mertebeden bir kalınlaştırmasıdır. Bir $f : X \to S$ morfizması için bir *test karesi*, böyle bir $T_0 \subseteq T$ ikilisinden ve $T_0$ üzerinde uyuşan $u : T_0 \to X$ ve $T \to S$ morfizmalarından oluşur. Bir *kaldırma*, $T_0$'a kısıtlaması $u$ olan bir $T \to X$ $S$-morfizmasıdır (@fig:smo-lifting). Aşağıdaki teorem **sonsuz küçük kaldırma ölçütü**dür (infinitesimal lifting criterion).

::: figure fig:smo-lifting {fig=g13-smo-lifting width=0.75}
Bir test karesi. $T_0$ noktası $X$'e, onun $T$ kalınlaştırması $S$'ye gider. Bir kaldırma köşegen oktur: $T$ üzerindeki küçük vektöre $X$'te nereye gideceğini söyler.
:::

::: theorem thm:smo-lifting (Sonsuz küçük kaldırma ölçütü) {lean="none: the proof is long and is left to a later pass"}
$f : X \to S$ yerel olarak sonlu sunumlu olsun.

1. $f$, ancak ve ancak her test karesi için $T$'nin her noktasının, $u|_{T_0 \cap T'}$'nün bir $T' \to X$ kaldırması olacak biçimde, $T$ içinde bir $T'$ açık komşuluğu varsa pürüzsüzdür.
2. $f$, ancak ve ancak her test karesinin en çok bir kaldırması varsa dallanmamıştır.
3. $f$, ancak ve ancak her test karesinin yalnız bir kaldırması varsa étaledir.
:::

::: proof
İspatın dört adımı vardır. $R$ üzerinde doğrusal cebir, standart pürüzsüz bir cebir için kaldırmaları verir. Sonra yapıştırırız. Öteki yönde özel test kareleri kullanırız: biriciklik için $B \oplus \Omega_{B/A}$ halkasını, varlık için $P/J^2$'yi.

*Adım 1. Standart pürüzsüz cebirler.* $B$, @eq:smo-standard biçiminde olsun ve $\varphi : B \to R/I$ verilsin. $(\varphi(x_1), \dots, \varphi(x_n))$'yi kaldıran bir $c \in R^n$ seçin. O zaman bütün $i$'ler için $f_i(c) \in I$'dır. $f_i(c + h) = 0$ olan bir $h \in I^n$ arıyoruz. $I^2 = 0$ olduğundan Taylor formülü şunu verir:
$$ f_i(c + h) = f_i(c) + \sum_{j = 1}^{n} \frac{\partial f_i}{\partial x_j}(c)\,h_j . $$ {#eq:smo-newton}
$h_{r + 1} = \dots = h_n = 0$ koyun. $h_1, \dots, h_r$ için $r$ doğrusal denklem elde ederiz. Bunların determinantı $I$ modülünde tersinirdir, dolayısıyla $I$ nilpotent olduğundan $R$'de tersinirdir. Bu yüzden $R^r$'de bir çözüm vardır ve $f_i(c)$'ler $I$'da olduğundan çözüm $I^r$'dedir. Demek ki $\varphi$'nin bir kaldırması vardır. $r = n$ ise $\Omega_{B/A} = 0$'dır ve @lem:smo-lifts gereğince kaldırma biriciktir.

*Adım 2. Pürüzsüz, dallanmamış ve étaleden kaldırmalara.* Bir test karesi verilsin ve $t \in T$ olsun. $T$ ve $T_0$'ın uzayları aynıdır. $f(U) \subseteq V$ olan $U = \operatorname{Spec} B \ni u(t)$ ve $V = \operatorname{Spec} A$ afin açık kümelerini ve $T$'de, $U$'nun ve $V$'nin içine gönderilen bir $T' = D(g) \ni t$ seçin. $u$'yu kaldıran bir $T' \to X$ morfizmasının görüntüsü $U$'dadır. Demek ki $T'$ üzerindeki kaldırmalar, $B \to R_g/IR_g$'nin @lem:smo-lifts anlamındaki kaldırmalarıdır.

$f$ pürüzsüz ise $B$'yi standart pürüzsüz alabiliriz ve Adım 1 gereğince $T'$ üzerinde bir kaldırma vardır. $f$ dallanmamış ise $\Omega_{B/A} = 0$'dır ve böyle her $T'$ üzerinde en çok bir kaldırma vardır. O zaman $T$ üzerindeki iki kaldırma $T$'nin bir örtüsü üzerinde uyuşur, dolayısıyla eşittirler. $f$ étale ise böyle her $T'$ üzerinde yalnız bir kaldırma vardır. Biriciklik gereğince bu kaldırmalar kesişimler üzerinde uyuşur ve $T$ üzerinde bir kaldırmaya yapışırlar (@prop:lrs-glue-morphisms).

*Adım 3. Biriciklik dallanmamışı verir.* $f(U) \subseteq V$ ile $U = \operatorname{Spec} B \subseteq X$ ve $V = \operatorname{Spec} A \subseteq S$ olsun. $u : \operatorname{Spec} B = U \to X$ içermesiyle $R = B \oplus \Omega_{B/A}$ ve $I = \Omega_{B/A}$ olsun. $b \mapsto (b, 0)$ ve $b \mapsto (b, db)$ dönüşümleri iki kaldırma verir. Yalnızca bir kaldırma varsa $d = 0$ ve $\Omega_{B/A} = 0$'dır.

*Adım 4. Varlık pürüzsüzü verir.* $x \in X$ olsun ve $f(U) \subseteq V$ olan $U = \operatorname{Spec} B \ni x$ ve $V = \operatorname{Spec} A$ alın. $J$ sonlu üreteçli olmak üzere (@prop:mph-presentation), $P = A[x_1, \dots, x_n]$ ile $B = P/J$ yazın. $R = P/J^2$, $I = J/J^2$ ve $u : \operatorname{Spec} B \to X$ içermesini alın. Varsayım gereğince $g(x) \neq 0$ olan bir $g \in P$ ve $D(g) \subseteq \operatorname{Spec} P/J^2$ üzerinde bir kaldırma vardır. Bu, $A$-cebirlerinin bir $B \to (P/J^2)_g$ homomorfizmasıdır. $g \in B$'nin görüntüsü $g$'den, karesi sıfır olan bir elemanla ayrılır, dolayısıyla tersinirdir. Bu yüzden
$$ s : B_g \to P_g/J_g^2 $$
homomorfizmasını elde ederiz ve bunun $P_g/J_g^2 \to B_g$ ile bileşkesi birim dönüşümdür. @thm:smo-sequences ve @prop:smo-base-change gereğince
$$ \beta : J_g/J_g^2 \to B_g \otimes_P \Omega_{P/A} = \bigoplus_{i = 1}^{n} B_g\,dx_i $$
dönüşümü için $\rho\beta = 1$ olan bir $\rho$ doğrusal dönüşümü vardır. Bu, $\kappa(x)$ ile tensör çarpımından sonra da doğru kalır. Demek ki $J/J^2 \otimes \kappa(x) \to \kappa(x)^n$ birebirdir. Burada parçalanmaya ihtiyacımız vardı: o olmadan birebir bir dönüşüm tensör çarpımında bu özelliği yitirebilir.

Sınıfları $J/J^2 \otimes \kappa(x) = J \otimes_P \kappa(x)$'in bir tabanı olan $f_1, \dots, f_r \in J$ seçin. @prop:qcoh-nakayama gereğince, $h(x) \neq 0$ olan bir $h \in P$'yi tersinir yaptıktan sonra $J$'yi üretirler. Demek ki $B_h = P_h/(f_1, \dots, f_r)$'dir. $\kappa(x)^n$'deki $(\partial f_i/\partial x_j)_j$ vektörleri doğrusal bağımsızdır, dolayısıyla bir $r \times r$ minörü $x$'te $0$ değildir. @lem:smo-minor gereğince $f$, $x$'te pürüzsüzdür.

*Sonuç.* Adım 1, 2 ve 4 birinci maddeyi, Adım 2 ve 3 ikinci maddeyi ispatlar. Her test karesinin yalnız bir kaldırması varsa $f$, Adım 4 gereğince pürüzsüz ve Adım 3 gereğince dallanmamıştır. Demek ki göreli boyutu $0$'dır ve $f$ étaledir.
:::

Pürüzsüz bir morfizma için, $T$ afin olduğundan, global bir $T \to X$ kaldırması bile vardır. Bunun ispatı kuazi koherent demetlerin kohomolojisini gerektirir ve bunu kullanmıyoruz [@grothendieck1967].

Ölçüt denklemlerden değil, yalnızca morfizmalardan söz eder. Demek ki @exr:smo-etale-maps alıştırmasındaki gibi biçimsel gerekçeler için yararlıdır.

## Hensel lemması

::: corollary cor:smo-hensel (Pürüzsüz şemalar için Hensel lemması) {lean="none: the proof is long and is left to a later pass"}
$R$, maksimal ideali $\mathfrak{m}$ ve kalan sınıfı cismi $\kappa$ olan bir tam yerel halka olsun (@def:acmp-complete-local). $X \to \operatorname{Spec} R$ pürüzsüz olsun. O zaman her $x_0 : \operatorname{Spec}\kappa \to X$ $R$-morfizması bir $\operatorname{Spec} R \to X$ $R$-morfizmasına genişler. $X$, $R$ üzerinde étale ise genişleme biriciktir.
:::

::: proof
$x_0$'ın görüntüsünü içeren ve $\operatorname{Spec} R$'nin bir $V$ afin açık kümesi üzerinde standart pürüzsüz olan bir $U = \operatorname{Spec} B$ seçin. $V$ kapalı noktayı içerdiğinden $V = \operatorname{Spec} R$'dir. $\operatorname{Spec} R$'den çıkan ve kapalı noktayı $U$'nun içine gönderen bir morfizmanın görüntüsü $U$'dadır. Demek ki $B \to R$ homomorfizmalarını arıyoruz. $R/\mathfrak{m}^{i + 1} \to R/\mathfrak{m}^i$'nin $I$ çekirdeği $i \ge 1$ için $I^2 = 0$'ı sağlar. Yukarıdaki Adım 1 gereğince $B \to R/\mathfrak{m}$'yi $B \to R/\mathfrak{m}^2$'ye, sonra $B \to R/\mathfrak{m}^3$'e kaldırabiliriz ve böyle sürer. $R$, $R/\mathfrak{m}^i$'lerin limiti olduğundan kaldırmalar $B \to R$'yi verir. Étale durumda her kaldırma biriciktir.
:::

$B = R[x]/(f)$ için bu, A7, @prop:acmp-hensel önermesidir: $f'(a) \notin \mathfrak{m}$ koşulu, $B$'nin kapalı lifin $x = a$ noktasında $R$ üzerinde étale olduğunu söyler.

::: example ex:smo-root-two ($2$'nin bir karekökü)
$R = \mathbb{Z}_7$ ve $f = x^2 - 2$ olsun. $\mathbb{F}_7$'de $x = 3$'te türev $6 \neq 0$'dır. Demek ki $\operatorname{Spec} R[x]/(f)$ orada $R$ üzerinde étaledir ve $3$'ün her $7^n$ modülünde yalnız bir kaldırması vardır. @eq:smo-newton gereğince bir sonraki çözüm, $2ch = -(c^2 - 2)$ ile $c + h$'dir. $c = 3$'ten $49$ modülünde $6h \equiv -7$ elde ederiz, dolayısıyla $h = 7$ ve çözüm $10$'dur. Aynı yolla $343$ modülünde $108$'i ve $2401$ modülünde $2166$'yı elde ederiz. Gerçekten de $2166^2 - 2 = 1954 \cdot 2401$'dir.
:::

::: check chk:smo-lifting
1. $x^2 + y^2 = 1$'in $27$ modülünde kaç çözümü vardır? $3$ modülündeki $4$ çözümü kullanın.
2. $x^2 = 5$ denkleminin $2$ modülünde ve $4$ modülünde bir çözümü vardır. $8$ modülünde de var mıdır? @cor:smo-hensel neden uygulanamaz?
3. $X \to S$ bir açık daldırma olsun. Teoremin 3. maddesini doğrulayın.
4. $\operatorname{Spec} k[x, y]/(xy)$'nin orijinde $k$ üzerinde pürüzsüz olmadığını gösteren test karesini bulun. $R = k[t]/(t^3)$'ü deneyin.
:::
