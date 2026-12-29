---
title: Tipleri bir formül ailesiyle ayırmak
source: content/F8-model-theory/07-types-saturation/04-mtyp-separation.md
source_hash: "fdaa65a9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 4 niceleyici elemeyi ortak alt yapılarla test etti. Tipler ikinci bir test verir: niceleyicisiz formüller bütün tam tipleri birbirinden ayırmaya yetiyorsa bir teoride niceleyici eleme vardır. Bu kısım testin herhangi bir formül ailesi için genel bir biçimini ispatlar, Kısım 7.9 ise onu bir yönteme çevirir.

## Ayırma teoremi

$T$ bir $\mathcal{L}$-teorisi ve $n \geq 1$ olsun. $S_n(T)$'nin, $\mathfrak{M} \models T$ ve $b \in M^n$ olan $\operatorname{tp}^{\mathfrak{M}}(b)$ tiplerinin kümesi olduğunu hatırlayın. Her $p \in S_n(T)$, $T \models \forall x \, \psi$ olan her $\psi(x)$ formülünü içerir. $T \models \forall x \, (\varphi \leftrightarrow \psi)$ ise iki formülün $T$ *modülünde denk* olduğunu söyleriz.

::: theorem thm:mtyp-separation (Tiplerle ayırma)
$T$ bir $\mathcal{L}$-teorisi, $n \geq 1$ ve $\Delta$, $x = (x_1, \dots, x_n)$ değişkenlerinde $\mathcal{L}$-formüllerinden oluşan ve iki özelliği olan bir küme olsun.

1. $\Delta$, $T$ modülünde denklik farkıyla $\wedge$, $\vee$ ve $\neg$ altında kapalıdır. Yani $\delta, \delta' \in \Delta$ için $\Delta$'nın en az birer üyesi $T$ modülünde $\delta \wedge \delta'$'ne, $\delta \vee \delta'$'ne ve $\neg \delta$'ya denktir.
2. $\Delta$, $T$'nin hiçbir modelinde doğru olmayan bir $\bot_\Delta$ formülü içerir.

Bütün $p, q \in S_n(T)$ için $p \cap \Delta = q \cap \Delta$ olmasının $p = q$ olmasını gerektirdiğini varsayalım. O zaman her $\varphi(x)$ $\mathcal{L}$-formülü $T$ modülünde $\Delta$'nın bir üyesine denktir.
:::

::: proof
$\varphi(x)$'i sabit tutalım. $c = (c_1, \dots, c_n)$ yeni sabit semboller olsun. $p \in S_n(T)$ için $p_\Delta = p \cap \Delta$ yazın. $\delta_1, \dots, \delta_k \in p_\Delta$ ise $\Delta$'nın $\delta_1 \wedge \dots \wedge \delta_k$'ye denk olan üyesi de $p$ içindedir. Demek ki $p_\Delta$, denklik farkıyla tümel evetleme altında kapalıdır.

*İddia 1.* $\varphi \in p$ olan her $p \in S_n(T)$ için $T \models \forall x \, (\delta_p \to \varphi)$ olan bir $\delta_p \in p_\Delta$ vardır.

$p_\Delta$'nın hiçbir üyesinin bu özelliği taşımadığını varsayalım.

*Adım 1, yeni semboller.* $c$ sabitleri.

*Adım 2, cümleler.* $\Sigma = T \cup \{\delta(c) : \delta \in p_\Delta\} \cup \{\neg \varphi(c)\}$ olsun.

*Adım 3, sonlu bir parça.* $\Sigma$'nın sonlu bir parçası $T \cup \{\delta(c), \neg \varphi(c)\}$'den çıkar; burada $\delta \in p_\Delta$, $p_\Delta$'nın geçen sonlu sayıda üyesinin tümel evetlemesine, hiçbiri geçmiyorsa $\neg \bot_\Delta$'ya denktir.

*Adım 4, sonlu parçanın bir modeli.* Varsayım gereğince $T \not\models \forall x \, (\delta \to \varphi)$ olur. Demek ki $T$'nin en az bir $\mathfrak{N}$ modelinde $\delta(b)$ ve $\neg \varphi(b)$ olan bir $b$ sıralısı vardır. $c$'ye $b$ değerini verin.

Kompaktlık gereğince $\Sigma$'nın bir modeli vardır. $b$, $c$'nin bu modeldeki değeri, $q$ da $b$'nin tipi olsun; demek ki $q \in S_n(T)$ ve $q \supseteq p_\Delta$ olur. $\delta \in q_\Delta$ olsun. $\delta \notin p$ ise $\neg \delta \in p$ olur ve $\Delta$'nın $\neg \delta$'ya denk bir üyesi $p_\Delta \subseteq q$ içindedir. $\delta \in q$ olduğundan bu olanaksızdır. Demek ki $q_\Delta = p_\Delta$ ve teoremin varsayımı gereğince $q = p$ olur. Ama $\neg \varphi \in q$ ve $\varphi \in p$'dir; bu bir çelişkidir.

*İddia 2.* $\varphi$'yi içeren ve $T \models \forall x \, (\varphi \to \delta_{p_1} \vee \dots \vee \delta_{p_k})$ koşulunu sağlayan sonlu sayıda $p_1, \dots, p_k$ tipi vardır.

Böyle olmadığını varsayalım.

*Adım 1, yeni semboller.* $c$ sabitleri.

*Adım 2, cümleler.* $\Sigma' = T \cup \{\varphi(c)\} \cup \{\neg \delta_p(c) : p \in S_n(T), \varphi \in p\}$ olsun.

*Adım 3, sonlu bir parça.* Sonlu bir parça, $\varphi$'yi içeren bazı $p_1, \dots, p_k$ tipleri için $T \cup \{\varphi(c), \neg \delta_{p_1}(c), \dots, \neg \delta_{p_k}(c)\}$ kümesinin içindedir.

*Adım 4, sonlu parçanın bir modeli.* Varsayım gereğince $T \not\models \forall x \, (\varphi \to \delta_{p_1} \vee \dots \vee \delta_{p_k})$ olur. $T$'nin, $\varphi$'yi sağlayan ve hiçbir $\delta_{p_i}$'yi sağlamayan bir sıralısı bulunan bir modeli, $c$ bu sıralıyla yorumlandığında, sonlu parçanın bir modelidir.

Kompaktlık gereğince $\Sigma'$'nün, $c$'nin değeri bir $b$ sıralısı olan bir modeli vardır. $b$'nin $q$ tipi $\varphi$'yi içerir, dolayısıyla $\delta_q$ tanımlıdır ve $\delta_q \in q$ olur. Ama $\neg \delta_q(c) \in \Sigma'$ olduğundan $\neg \delta_q \in q$ olur; bu bir çelişkidir.

*Sonuç.* $\delta \in \Delta$, $\delta_{p_1} \vee \dots \vee \delta_{p_k}$'ya denk olsun; $k = 0$ ise $\delta = \bot_\Delta$ olsun. İddia 2 gereğince $T \models \forall x \, (\varphi \to \delta)$ olur. İddia 1 gereğince her $\delta_{p_i}$, $T$ modülünde $\varphi$'yi gerektirir, dolayısıyla $T \models \forall x \, (\delta \to \varphi)$ olur.
:::

$k = 0$ durumu, $T$'nin hiçbir modelinde $\varphi$'nin çözümü yoksa ortaya çıkar. $\Delta$'nın yanlış bir formül içermek zorunda olmasının nedeni budur.

Bölüm 4 iki modeli ortak bir alt yapı aracılığıyla karşılaştırır (@thm:qelm-separation). Burada karşılaştırma tam tipler üzerinden yürür ve $\Delta$'nın niceleyicisiz formüllerden oluşması gerekmez.

## Tipler aracılığıyla niceleyici eleme

$T$'nin bir modelindeki bir $b$ sıralısı için $\operatorname{qftp}(b)$ *niceleyicisiz tipi*, $\operatorname{tp}(b)$ içindeki niceleyicisiz formüllerin kümesidir.

::: corollary cor:mtyp-elimination (Niceleyicisiz tipler tiplere karar verir)
$T$ bir $\mathcal{L}$-teorisi olsun. Her $n \geq 1$ için, $T$'nin modellerinde uzunluğu $n$ ve niceleyicisiz tipi aynı olan herhangi iki sıralının tiplerinin de aynı olduğunu varsayalım. O zaman $n \geq 1$ olan her $\varphi(x_1, \dots, x_n)$ $\mathcal{L}$-formülü $T$ modülünde niceleyicisiz bir $\theta(x_1, \dots, x_n)$ formülüne denktir. Buna ek olarak $\mathcal{L}$'nin bir sabit sembolü varsa ya da $T$ tamsa $T$'de niceleyici eleme vardır.
:::

::: proof
$\Delta$, $x$ değişkenlerindeki niceleyicisiz formüllerin kümesi olmak üzere @thm:mtyp-separation teoremini uygulayın. $\Delta$ bağlaçlar altında kapalıdır ve $x_1 \neq x_1$'i içerir. İki $b$ ve $b'$ sıralısı için $\operatorname{tp}(b) \cap \Delta = \operatorname{tp}(b') \cap \Delta$ koşulu, niceleyicisiz tiplerinin aynı olduğunu söyler.

Bir $\sigma$ cümlesi aynı zamanda $x_1$ değişkeninde bir formüldür. Demek ki $T$ modülünde niceleyicisiz bir $\theta(x_1)$'e denktir. $\mathcal{L}$'nin bir $e$ sabit sembolü varsa $T \models \sigma \leftrightarrow \theta(e)$ olur, çünkü $T \models \forall x_1 \, (\sigma \leftrightarrow \theta(x_1))$ olur ve hiçbir yapı boş değildir. $T$ tamsa $T \models \sigma$ ya da $T \models \neg \sigma$ olur ve $\sigma$, $T$ modülünde $\neg \bot$'a ya da $\bot$'a denktir.
:::

@ex:qelm-empty gereğince, sabitler ve tamlık olmadan son kısım geçerli olmayabilir. Sonucun karşıtı da doğrudur. $T$'de niceleyici eleme varsa her formül, $\operatorname{qftp}(b)$'nin bir üyesine ya da birinin değillemesine denktir. Demek ki $\operatorname{qftp}(b)$, $\operatorname{tp}(b)$'ye karar verir.

## İki eşit tip ve iki farklı tip

::: example ex:mtyp-square-root (İkinin karekökleri)
$\mathcal{L}_{\mathrm{ring}}$ halkaların dili olsun ve bu dilde $\mathbb{R}$ ile $\mathbb{C}$ cisimlerini ele alın.

Parametresiz niceleyicisiz bir $\theta(x)$ formülü, $f \in \mathbb{Z}[x]$ olan $f(x) = 0$ denklemlerinin bir Boole bileşimidir. $x^2 - 2$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir, dolayısıyla $\sqrt{2}$'nin ve $-\sqrt{2}$'nin minimal polinomudur. Dolayısıyla $f(\sqrt{2}) = 0$, ancak ve ancak $x^2 - 2$, $\mathbb{Q}[x]$ içinde $f$'yi bölüyorsa, bu da ancak ve ancak $f(-\sqrt{2}) = 0$ ise geçerlidir. Demek ki iki cismin her birinde $\operatorname{qftp}(\sqrt{2}) = \operatorname{qftp}(-\sqrt{2})$ olur.

*$\mathbb{C}$ içinde tipler eşittir.* $\mathbb{Q}$ asal cismi, parametresiz tanımlanabilir elemanlardan oluşur, dolayısıyla $\emptyset$ üzerindeki bir tip $\mathbb{Q}$ üzerindeki tipi belirler. @prop:mtyp-prime-ideals gereğince $\mathbb{Q}$ üzerindeki iki tipin de ideali $(x^2 - 2)$'dir, dolayısıyla bu tipler eşittir. Bu, @cor:acfm-complete ile uyuşur: $\operatorname{ACF}_0$ teorisinde niceleyici eleme vardır.

*$\mathbb{R}$ içinde tipler farklıdır.* $\exists y \, (y \cdot y = x)$ formülü $\sqrt{2}$'de doğru, $-\sqrt{2}$'de yanlıştır, çünkü $\mathbb{R}$ içinde kareler negatif değildir. Demek ki niceleyicisiz tip tipe karar vermez ve $\mathbb{R}$ cisminin $\mathcal{L}_{\mathrm{ring}}$ dilindeki teorisinde niceleyici eleme yoktur. Formül sıralamayı tanımlar: $x \geq 0$. $\mathcal{L}_{\mathrm{or}}$ dilinde $0 < x$ atomik formülü iki tipi ayırır ve @thm:rcfm-tarski gereğince teoride niceleyici eleme vardır.
:::

@fig:mtyp-separation, $\mathbb{R}$ içinde iki tipi ayıran formülü gösterir.

::: figure fig:mtyp-separation {fig=f8-mtyp-separation width=0.75}
Gerçek düzlemde $y^2 = x$ eğrisi. $x$ ekseninin $\sqrt{2}$ noktasının hizasında eğrinin iki noktası vardır, dolayısıyla $\exists y \, (y \cdot y = x)$ orada doğrudur. $-\sqrt{2}$'nin hizasında hiç noktası yoktur. Resim yalnızca gerçek noktaları gösterir; $\mathbb{C}$ üzerinde eğrinin her noktanın hizasında noktası vardır.
:::

::: check chk:mtyp-separation

1. @thm:mtyp-separation teoreminde $\Delta$, $x$ değişkenlerindeki bütün $\mathcal{L}$-formüllerinin kümesi olsun. Varsayım doğru mudur? O zaman teorem ne söyler?
2. İspat $\bot_\Delta$ formülünü nerede kullanır? Hangi $\varphi$ formülleri ona denktir?
3. $\mathbb{Q}$ cisminde $\operatorname{tp}(2)$'yi $\operatorname{tp}(3)$'ten hangi formül ayırır? Niceleyicisiz tipleri aynı mıdır?
:::
