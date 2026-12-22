---
title: Alıştırmalar
source: content/F2-logic/04-propositional-completeness/exercises.md
source_hash: "a6478023"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:psc-not-derivable {level=1}
Sağlamlığı kullanarak her iddiayı gösterin. Karşı modeli verin.

1. $p \to q \nvdash \neg p \to \neg q$
2. $\nvdash (p \to q) \to (q \to p)$
3. $\neg (p \wedge q) \nvdash \neg p$
4. $p \vee q, \ p \to r \nvdash r$
:::

::: exercise exr:psc-consistent-sets {level=1}
Bu kümelerden hangileri tutarlıdır? Tutarlı bir küme için onu sağlayan bir atama, tutarsız bir küme için ise $\bot$'un bir türetimini verin.

1. $\{p \vee q, \ \neg p, \ \neg q\}$
2. $\{p \to q, \ \neg q, \ p \vee q\}$
3. $\{p_n \vee p_{n + 1} : n \in \mathbb{N}\} \cup \{\neg p_n \vee \neg p_{n + 1} : n \in \mathbb{N}\}$
4. $\{p_0\} \cup \{p_n \to \neg p_{n + 1} : n \in \mathbb{N}\} \cup \{p_2 \to p_3\}$
:::

::: exercise exr:psc-maximal-basic {level=1}
$\Gamma$ maksimal tutarlı bir küme olsun. Şunları gösterin:

1. $\Gamma$ her totolojiyi içerir;
2. $\varphi \vee \psi \in \Gamma$ ve $\neg \varphi \in \Gamma$ ise $\psi \in \Gamma$ olur;
3. ancak ve ancak $\neg \varphi \in \Gamma$ ya da $\neg \psi \in \Gamma$ ise $\neg (\varphi \wedge \psi) \in \Gamma$;
4. her $\varphi \in \Gamma$ için $\Gamma \setminus \{\varphi\}$ kümesi maksimal tutarlı değildir.
:::

::: exercise exr:psc-completeness-converse {level=2}
1. @prop:psc-completeness-form önermesinin karşıtını ispatlayın: bütün $\Gamma$ ve $\varphi$ için $\Gamma \models \varphi$ olması $\Gamma \vdash \varphi$ olmasını gerektiriyorsa, her tutarlı küme sağlanabilirdir.
2. Ancak ve ancak bir $\varphi$ formülü için $\Gamma \vdash \varphi$ ve $\Gamma \vdash \neg \varphi$ ise $\Gamma$'nın tutarsız olduğunu gösterin.
3. Ancak ve ancak her $\varphi$ için $\Gamma \nvdash \varphi \wedge \neg \varphi$ ise $\Gamma$'nın tutarlı olduğunu gösterin.
:::

::: exercise exr:psc-iff-case {level=2}
Bölüm 3, $\varphi \leftrightarrow \psi$ ifadesini $(\varphi \to \psi) \wedge (\psi \to \varphi)$ olarak okur. $\Gamma$ maksimal tutarlı olsun.

1. Ancak ve ancak $\varphi$ ile $\psi$'nin ikisi de $\Gamma$'daysa ya da hiçbiri $\Gamma$'da değilse $\varphi \leftrightarrow \psi \in \Gamma$ olduğunu gösterin.
2. Doğruluk lemmasının (@lem:psc-truth-lemma) $\leftrightarrow$ durumunu, $\wedge$ durumuna başvurmadan çıkarın.
:::

::: exercise exr:psc-maximal-is-assignment {level=2}
Bir $v$ ataması için $\Gamma_v$, $\overline{v}(\varphi) = 1$ olan $\varphi$ formüllerinin kümesi olsun.

1. $\Gamma$ maksimal tutarlı ve $v$, @sec:psc-completeness kısmındaki atama olsun. $\Gamma = \Gamma_v$ olduğunu gösterin.
2. $v \neq u$ ise $\Gamma_v \neq \Gamma_u$ olduğunu gösterin.
3. $v \mapsto \Gamma_v$ eşlemesinin, atamalardan maksimal tutarlı kümelere birebir örten bir fonksiyon olduğu sonucuna varın.
:::

::: exercise exr:psc-infinite-path {level=2}
Her küme için bunun bir ikili dizgiler ağacı olup olmadığına karar verin. Her sonsuz ağaç için bütün sonsuz yollarını bulun.

1. Her $1$ sembolünün hemen ardından bir $0$ geldiği ya da son sembol olduğu dizgiler.
2. $m \leq n$ olmak üzere $0^n 1^m$ dizgileri. Burada $0^n$, $n$ tane $0$ sembolünden oluşan dizgidir.
3. $0$ sembollerinin sayısı, $1$ sembollerinin sayısından az olmayan dizgiler.
4. Her başlangıç diliminde $1$ sembollerinin sayısı, $0$ sembollerinin sayısından en çok bir fazla olan $\sigma$ dizgileri.
:::

::: exercise exr:psc-three-valued {level=2}
@prop:psc-peirce-not-intuitionistic önermesindeki üç değeri kullanın.

1. $\nvdash_{\mathrm{i}} (\neg p \to \neg q) \to (q \to p)$ olduğunu gösterin.
2. $(p \to q) \vee (q \to p)$ formülünün her üç değerli atama altında $1$ değerini aldığını gösterin. Bundan $\vdash_{\mathrm{i}} (p \to q) \vee (q \to p)$ sonucu çıkar mı?
3. $\neg p \vee \neg \neg p$ formülünün her üç değerli atama altında $1$ değerini aldığını gösterin. 2. ve 3. maddeler yöntem hakkında ne söylüyor?
:::

::: exercise exr:psc-finite-cover {level=2}
$\Gamma$, her atamanın $\Gamma$'nın en az bir formülünü sağladığı bir formül kümesi olsun. $\varphi_1 \vee \dots \vee \varphi_k$ bir totoloji olacak şekilde, $\Gamma$'da sonlu sayıda $\varphi_1, \dots, \varphi_k$ formülünün bulunduğunu gösterin. $\{\neg \varphi : \varphi \in \Gamma\}$ kümesi için @thm:psc-compactness teoremini kullanın.
:::

::: exercise exr:psc-konig-from-compactness {level=3}
König lemmasını (@thm:psc-konig) kompaktlık teoreminden ispatlayın. $T$ sonsuz bir ikili dizgiler ağacı olsun ve her $\sigma$ ikili dizgisi için “$\sigma$, yolun bir başlangıç dilimidir” diye okunan bir $p_\sigma$ değişkeni alın. Üç şeyi söyleyen bir $\Gamma$ formül kümesi yazın. Her $n$ için $T$'deki uzunluğu $n$ olan dizgilerden tek biri yolun üzerindedir. $T$'nin dışındaki hiçbir dizgi yolun üzerinde değildir. Yolun üzerindeki bir dizginin başlangıç dilimleri da yolun üzerindedir. $\Gamma$'nın sonlu sağlanabilir olduğunu gösterin.
:::

::: exercise exr:psc-order-extension {level=3}
@ex:psc-order örneğini tamamlayın.

1. $\Gamma$'yı sağlayan bir atamanın, $p_{x, y}$ doğru olduğunda $x \preceq y$ biçiminde $X$ üzerinde bir $\preceq$ tam sıralaması tanımladığını ve $x \leq y$ ise $x \preceq y$ olduğunu gösterin.
2. Sonlu bir $Y$ kümesi üzerindeki bir kısmi sıralamanın, $Y$ üzerinde bir tam sıralamanın içinde yer aldığını gösterin. $Y$'nin büyüklüğü üzerinde tümevarım ve bir minimal eleman kullanın.
3. $\Gamma$'nın sonlu sağlanabilir olduğunu gösterin ve sonuca varın.
:::

::: exercise exr:psc-three-colors {level=3}
Burada bir çizge, bir sayılabilir $V$ köşe kümesi ile bir $E$ ayrıt kümesinden oluşur. Her ayrıt iki köşeden oluşan bir kümedir. $k$ renkli bir boyama, her köşeye $k$ renkten birini verir ve her ayrıtın iki ucunda farklı renkler bulunur. $G$, şu özelliği taşıyan bir çizge olsun: $V$'nin her sonlu $W$ alt kümesi, $E$'nin $W$'nun köşeleri arasındaki ayrıtlarıyla birlikte $3$ renkle boyanabilir. $G$'nin $3$ renkle boyanabildiğini gösterin. Formül kümesini yazın ve onun sonlu bir alt kümesinin sağlanabilir olduğunu kontrol edin.
:::

::: exercise exr:psc-interpolation {level=3}
$\models \varphi \to \psi$ olsun ve $q_1, \dots, q_m$, hem $\varphi$'de hem $\psi$'de bulunan değişkenler olsun. Bir ara formül, değişkenleri $q_1, \dots, q_m$ arasında olan ve $\models \varphi \to \chi$ ile $\models \chi \to \psi$ koşullarını sağlayan bir $\chi$ formülüdür. $\neg \bot$ için $\top$ yazın.

1. $p$ değişkeni $\varphi$'de bulunsun, $\psi$'de bulunmasın. @sec:plf-substitution kısmındaki yerine koymayla $\varphi' = \varphi[\top/p] \vee \varphi[\bot/p]$ olsun. $\models \varphi \to \varphi'$ ve $\models \varphi' \to \psi$ olduğunu gösterin.
2. 1\. maddedeki adımı, $\varphi$'nin $\psi$'de bulunmayan her değişkeni için yineleyin ve bir ara formülün var olduğu sonucuna varın.
3. $\varphi$ ve $\psi$'nin ortak değişkeni yoksa ara formül nedir?
:::

::: exercise exr:psc-rows {level=3}
Bu alıştırma her totolojinin bir türetimini kurar ve böylece zayıf tamlığın ikinci bir ispatını verir. Bir $v$ ataması ve bir $p$ değişkeni için, $v(p) = 1$ ise $p^v = p$, $v(p) = 0$ ise $p^v = \neg p$ olsun. Bir $\varphi$ formülü için $\overline{v}(\varphi) = 1$ ise $\varphi^v = \varphi$, aksi hâlde $\varphi^v = \neg \varphi$ olsun.

1. $\varphi$'nin değişkenleri $p_1, \dots, p_n$ olsun. $\varphi$ üzerinde tümevarımla her $v$ için $p_1^v, \dots, p_n^v \vdash \varphi^v$ olduğunu gösterin.
2. $\varphi$ bir totoloji olsun. $p_n \vee \neg p_n$ üzerinde ${\vee}\mathrm{E}$ kullanarak (@prop:pnd-excluded-middle) her $v$ için $p_1^v, \dots, p_{n - 1}^v \vdash \varphi$ olduğunu gösterin. Bunu yineleyin ve $\vdash \varphi$ sonucuna varın.
3. 2\. madde, $n$ değişken için 1. maddenin kaç türetimini kullanır?
:::

::: exercise exr:psc-craig {level=4 source=craig1957}
W. Craig, birinci mertebeden mantık için bir interpolasyon teoremi ispatladı ve onu E. W. Beth'in tanımlar üzerine bir teoreminin yeni bir ispatını vermek için kullandı. Bu alıştırma, o kullanımın önerme mantığındaki biçimini ispatlar. $\Gamma(p, q_1, \dots, q_m)$, gösterilen değişkenlerle kurulmuş sonlu bir formül kümesi olsun. $\Gamma(p', q_1, \dots, q_m)$, $p$ yerine yeni bir $p'$ değişkeni konmuş aynı küme olsun. Şunu varsayın:
$$ \Gamma(p, q_1, \dots, q_m) \cup \Gamma(p', q_1, \dots, q_m) \models p \leftrightarrow p'. $$
Bu, $\Gamma$'nın $p$'nin değerini $q_1, \dots, q_m$'nin değerlerinden belirlediğini söyler.

1. $\gamma$ ve $\gamma'$ iki kümenin tümel evetlemeleri olsun. $\models (\gamma \wedge p) \to (\gamma' \to p')$ olduğunu gösterin.
2. @exr:psc-interpolation alıştırmasını kullanarak, değişkenleri $q_1, \dots, q_m$ arasında olan ve $\Gamma(p, q_1, \dots, q_m) \models p \leftrightarrow \chi$ koşulunu sağlayan bir $\chi$ formülü bulun.
3. $\Gamma = \{p \to (q_1 \wedge q_2), \ (q_1 \wedge q_2) \to p\}$ için ve $\Gamma = \{p \vee q_1, \ \neg p \vee \neg q_1\}$ için $\chi$'yi bulun.
:::

::: exercise exr:psc-de-bruijn-erdos {level=4 source=debruijn1951}
N. G. de Bruijn ve P. Erdős, bir sonsuz çizgenin her sonlu alt çizgesi $k$ renkle boyanabiliyorsa kendisinin de $k$ renkle boyanabildiğini ispatladı. @exr:psc-three-colors alıştırmasındaki tanımları kullanın, ama $V$ herhangi büyüklükte bir küme olsun.

1. Teoremi, @sec:psc-zorn kısmındaki @thm:psc-lindenbaum-zorn ve her değişken kümesi için tamlık teoremiyle ispatlayın.
2. Sonlu alt çizgeler üzerindeki koşulun şuna zayıflatılamayacağını gösterin: her sonlu alt çizge için, alt çizgeye bağlı bir $k$ vardır ve alt çizge $k$ renkle boyanabilir.
3. Düzlemdeki iki noktayı, aralarındaki uzaklık $1$ ise bir ayrıtla birleştirin. Şunu gösterin: bu çizge $k$ renkle boyanamıyorsa, ayrıtlarıyla birlikte sonlu bir nokta kümesi de $k$ renkle boyanamaz. $k = 2$ için böyle bir küme verin.
:::

::: exercise exr:psc-post {level=4 source=post1921}
E. Post, önerme mantığının tam olduğu ikinci bir anlam verdi [@post1921]: çöküş olmadan ona yeni bir yasa olarak hiçbir formül eklenemez. $\varphi$ totoloji olmayan bir formül olsun. Doğal çıkarımın kurallarına, her $\varphi[\psi_1/p_1, \dots, \psi_n/p_n]$ örneğine varsayımsız bir yaprak olarak izin veren aksiyom şemasını ekleyin. Yeni sistemin $\bot$'u türettiğini gösterin.

1. $\overline{v}(\varphi) = 0$ olan bir $v$ ataması seçin. $v(p_i) = 1$ ise her $p_i$ değişkenini $\top = \neg \bot$ ile, $v(p_i) = 0$ ise $\bot$ ile değiştirin. $\varphi^\circ$ örneğinin her atama altında $0$ değerini aldığını gösterin.
2. Eski sistemde $\vdash \neg \varphi^\circ$ olduğunu gösterin ve sonuca varın.
:::

::: exercise exr:psc-compute-branch {level=2 compute=true}
examples/F2/sat içindeki `Branch` fonksiyonunu kullanın ya da kısmi atamalar ağacında kendi aramanızı yazın.

1. $\Gamma = \{p \vee q, \neg p, q \to r\}$ kümesi için aramayı $r$, $q$, $p$ sırasıyla çalıştırın. Dalı ve düğüm sayısını bildirin. @fig:psc-partial-assignments ile karşılaştırın.
2. $\Gamma_n = \{p_n\} \cup \{p_n \to p_i : 1 \leq i < n\}$ olsun. Aramayı $n = 4, 8, 12, 16$ için $p_1, \dots, p_n$ sırasıyla ve $p_n, \dots, p_1$ sırasıyla çalıştırın. Düğüm sayılarını bildirin ve bunları açıklayın.
:::
