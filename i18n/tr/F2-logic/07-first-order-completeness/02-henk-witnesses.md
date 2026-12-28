---
title: Henkin tanıkları
source: content/F2-logic/07-first-order-completeness/02-henk-witnesses.md
source_hash: "e1631f05"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'deki bir ispatta “$P(x)$ olacak biçimde bir $x$ vardır” önermesi, böyle bir elemana ad vererek kullanılır: “$P(c)$ olacak biçimde bir $c$ olsun”. Bölüm 6'daki ${\exists}\mathrm{E}$ kuralı, bu hamlenin tek bir türetim içindeki biçimsel hâlidir. Bu kısımda bu hamleyi bütün teori için tek seferde yaparız. Her $\exists x \, \varphi$ cümlesi kendi yeni sabitini alır ve bir aksiyom, böyle bir eleman varsa sabitin bir örnek olduğunu söyler.

## Tanık dili

$\mathcal{L}$ dilinin cümleleri için sabitler eklediğimizde yeni dilde, yeni sabitlerden söz eden yeni $\exists x \, \varphi$ cümleleri ortaya çıkar ve bunların da tanıklara ihtiyacı vardır. Bu yüzden sabitler aşama aşama eklenir. @fig:henk-witness-chain içindeki resim dil zincirini gösterir.

::: definition def:henk-witness (Tanık dili ve tanık aksiyomları)
$\mathcal{L}$ bir dil olsun. $\mathcal{L}_0 \subseteq \mathcal{L}_1 \subseteq \mathcal{L}_2 \subseteq \cdots$ dillerini özyineleme ile tanımlayın. $\mathcal{L}_0 = \mathcal{L}$ olsun. $\mathcal{L}_n$ dilinin, $\exists x \, \varphi$ biçiminde olan ve ($n \geq 1$ için) $\mathcal{L}_{n - 1}$ dilinin cümlesi olmayan her $\sigma$ cümlesi için yeni bir $c_\sigma$ sabit sembolü alın ve $\mathcal{L}_{n + 1}$, bütün bu sabitlerin eklendiği $\mathcal{L}_n$ olsun. *Tanık dili*, $\mathcal{L}^{+} = \mathcal{L}_0 \cup \mathcal{L}_1 \cup \mathcal{L}_2 \cup \cdots$ birleşimidir. $\mathcal{L}^{+}$ dilinin $\sigma = \exists x \, \varphi$ cümlesi için $c_\sigma$ sabiti, $\sigma$ cümlesinin **Henkin tanığı** (Henkin witness) ve
$$ \exists x \, \varphi \to \varphi[c_\sigma/x] $$
cümlesi $\sigma$ cümlesinin *tanık aksiyomu*dur. Bütün tanık aksiyomlarının kümesi $W$'dir.
:::

$\mathcal{L}^{+}$ dilinin her $\exists x \, \varphi$ cümlesi sonlu sayıda sembolden oluşan bir dizgidir, dolayısıyla bir $\mathcal{L}_n$ dilinin cümlesidir ve böyle ilk $n$ ona $\mathcal{L}_{n + 1}$ içinde bir tanık verir. $\exists x \, \varphi$ bir cümle olduğundan $\varphi$ içinde $x$ dışında serbest değişken yoktur ve $\varphi[c_\sigma/x]$ bir cümledir. Bir sabit her değişken için yerine konabilir, bu yüzden hiçbir koşula gerek yoktur.

::: figure fig:henk-witness-chain {fig=f2-henk-witness-chain width=0.95}
Tek bir tekli bağıntı sembolü içeren $\mathcal{L} = \{P\}$ dili için dil zinciri. $\mathcal{L}_0$ dilinin $\exists x \, P(x)$, $\exists x \, \neg P(x)$ ve $\exists x \, (x = x)$ cümleleri, $\mathcal{L}_1$ içinde $c_1$, $c_2$ ve $c_3$ tanıklarını alır. $\mathcal{L}_1$ dilinin $\exists x \, (x = c_1)$ ve $\exists x \, (P(x) \wedge x \neq c_2)$ cümleleri yeni sabitlerden söz eder ve tanıklarını $\mathcal{L}_2$ içinde alır. $\mathcal{L}^{+}$ dilinin her cümlesi tanığını, sabitlerinin aşamasından bir aşama sonra alır.
:::

Tanık aksiyomu $\varphi[c_\sigma/x]$ cümlesinin doğru olduğunu söylemez. $\varphi$ özelliğini sağlayan bir eleman varsa $c_\sigma$ sabitinin de onu sağladığını söyler. $\exists x \, \varphi$ cümlesinin doğru olduğu bir yapıda $c_\sigma$ sabitini böyle bir elemanla yorumlayabiliriz ve aksiyom doğru olur. $\exists x \, \varphi$ cümlesinin yanlış olduğu bir yapıda ise aksiyom, $c_\sigma$ sabitinin her değeri için doğrudur. Bu, bir sonraki teorem için anlamsal bir gerekçe verir: tanıkları uygun biçimde yorumladığımızda $T$ teorisinin her modeli $T \cup W$ kümesinin de bir modeli olur (@exr:henk-witness-semantic). Ama tamlık teoremini ispatlamak için modelleri kullanamayız, çünkü ispatlamak istediğimiz şey modellerin varlığıdır. İspat sözdizimsel olmalıdır.

## Yeni bir sabit değişken gibi davranır

Hiçbir varsayımda geçmeyen bir sabit bilgi taşımaz, bu yüzden bir değişken gibi davranır. Sonraki lemma bunu kesin hâle getirir.

::: lemma lem:henk-new-constant (Yeni bir sabit değişken gibi davranır)
$D$, $c$ sabit sembolü olan bir dilde birinci mertebeden bir türetim olsun ve $y$, $D$ içinde geçmeyen bir değişken olsun. $D$ içindeki her $c$ bulunuşunu $y$ ile değiştirin. Sonuç olan $D'$ bir türetimdir ve onun sonucu ile açık varsayımları, $D$ türetiminin sonucunda ve açık varsayımlarında $c$ yerine $y$ yazılarak elde edilir.
:::

::: proof
$\psi'$, $\psi$ içinde $c$ yerine $y$ yazılmış hâli olsun ve $t'$ bir $t$ terimine uygulanan aynı işlem olsun. $D$ içindeki her $\psi$ formülünde $y$ bulunmaz. $D$ içindeki her $x$ değişkeni $y$'den farklıdır, bu yüzden $\psi$ üzerinde tümevarımla $(\psi[t/x])' = \psi'[t'/x]$ olur. Türetimler üzerinde tümevarımı (@lem:pnd-induction-derivations) kullanırız ve $D$ içindeki her adımın aynı kuralın bir adımına dönüştüğünü kontrol ederiz. Bölüm 3'teki kuralların terimler üzerinde koşulu yoktur ve kapatmaları değişmez. $\varphi$ içinde $x$ için yerine konabilen bir $t$ terimiyle ${\forall}\mathrm{E}$ ve ${\exists}\mathrm{I}$ için adım, $\varphi'$ içinde $t'$ terimiyle aynı kurala dönüşür. $t'$ terimindeki yeni $y$ değişkeni yerine konabilirdir, çünkü $D$ içindeki hiçbir niceleyici $y$ değişkenini bağlamaz. ${=}\mathrm{E}$ için de aynısı doğrudur. $x$ üzerinde ${\forall}\mathrm{I}$ ve ${\exists}\mathrm{E}$ için $\gamma'$ içindeki serbest değişkenler $\gamma$ içindekilerdir, $\gamma$ içinde $c$ geçiyorsa buna $y$ eklenir. $x \neq y$ olduğundan $x$, $\gamma'$ içinde yalnızca $\gamma$ içinde serbestse serbesttir. Bu yüzden özdeğişken koşulları yine sağlanır.
:::

::: corollary cor:henk-new-constant (Varsayımların söz etmediği sabitler)
$\Gamma$ bir formül kümesi ve $\varphi$ bir formül olsun.

1. $\Gamma \vdash \varphi$ ise, $c$ sabiti $\Gamma$ içinde geçmiyorsa ve $y$ değişkeni $\varphi$ içinde geçmiyorsa, $\Gamma \vdash \varphi[y/c]$ olur. Burada $\varphi[y/c]$, $\varphi$ içindeki her $c$ yerine $y$ yazılmış hâlidir.
2. $\mathcal{L}'$, $\mathcal{L}$ diline yeni sabit sembolleri eklenerek elde edilen dil olsun. $\Gamma$ ve $\varphi$ $\mathcal{L}$ içindeyse ve $\mathcal{L}'$ içindeki bir türetim $\Gamma \vdash \varphi$ veriyorsa, $\mathcal{L}$ içindeki bir türetim de $\Gamma \vdash \varphi$ verir.
:::

::: proof
1. $D$, $\Gamma$ kümesinden $\varphi$ formülünü türetsin ve $z$, $D$ içinde de $\varphi$ içinde de geçmeyen bir değişken olsun. @lem:henk-new-constant gereğince, $D$ içinde $c$ yerine $z$ yazılmış hâli, aynı varsayımlardan $\varphi[z/c]$ formülünü türetir, çünkü $c$ bu varsayımlarda yoktur. $z$ değişkeni bu varsayımlarda serbest değildir, bu yüzden ${\forall}\mathrm{I}$ kuralı $\forall z \, \varphi[z/c]$ verir. Sonra $y$ terimiyle ${\forall}\mathrm{E}$ kuralı $\varphi[z/c][y/z] = \varphi[y/c]$ verir. $y$ değişkeni $\varphi$ içinde geçmediği için $y$ terimi yerine konabilirdir.
2. $\mathcal{L}'$ içindeki bir $D$ türetimi sonlu sayıda yeni sabit kullanır. Onları, o andaki türetimde geçmeyen değişkenlerle birer birer değiştirin. @lem:henk-new-constant gereğince her sonuç bir türetimdir. Açık varsayımlar ve sonuç $\mathcal{L}$ içinde olduğundan değişmez. Son sonuç $\mathcal{L}$ içinde bir türetimdir.
:::

Madde 2 gereğince, $\mathcal{L}$ içindeki bir $T$ teorisi, yeni sabitleri olan daha büyük bir dilde bir teori olarak görüldüğünde $\mathcal{L}$ dilinin aynı cümlelerini türetir. Özel olarak $T$, $\mathcal{L}$ içinde ancak ve ancak $\mathcal{L}^{+}$ içinde tutarlıysa tutarlıdır ve $\bot$ türetiminin hangi dilde olduğunu söylememize gerek kalmaz.

## Tanıklar tutarlılığı korur

Sonraki lemma tek bir tanık aksiyomu ekler. İspatı, “$\exists x \, \varphi$ doğruysa $\varphi(c)$ olacak biçimde bir $c$ olsun. $c$ hakkında bundan başka bir şey bilinmiyor, bu yüzden bir çelişki çıkamaz” savının biçimsel hâlidir.

::: lemma lem:henk-one-witness (Tek bir tanık aksiyomu)
$S$ tutarlı bir cümle kümesi, $\exists x \, \varphi$ bir cümle ve $c$, $S$ içinde de $\varphi$ içinde de geçmeyen bir sabit sembolü olsun. O zaman $S \cup \{\exists x \, \varphi \to \varphi[c/x]\}$ tutarlıdır.
:::

::: proof
$S \cup \{\exists x \, \varphi \to \varphi[c/x]\} \vdash \bot$ olduğunu varsayın. ${\to}\mathrm{I}$ ile $S \vdash \neg (\exists x \, \varphi \to \varphi[c/x])$ olur. $y$, $\varphi$ içinde geçmeyen bir değişken olsun. @cor:henk-new-constant sonucunun 1. maddesi gereğince, $c$ sabiti $\varphi$ içinde olmadığından $S \vdash \neg (\exists x \, \varphi \to \varphi[y/x])$ olur. $y$ değişkeni $S$ cümlelerinde serbest değildir, bu yüzden ${\forall}\mathrm{I}$ kuralı $S \vdash \chi$ verir. Burada $\chi$ şu cümledir:
$$ \chi = \forall y \, \neg (\exists x \, \varphi \to \varphi[y/x]) . $$
$\chi \vdash \bot$ olduğunu gösteririz. Böylece $S \vdash \bot$ olur ve bu yanlıştır. Bölüm 3'ten iki kısa türetim, bütün $\alpha$ ve $\beta$ formülleri için $\neg (\alpha \to \beta) \vdash \alpha$ ve $\neg (\alpha \to \beta), \beta \vdash \bot$ verir (@exr:henk-two-derivations). $\chi$ cümlesinden, $y$ terimiyle ${\forall}\mathrm{E}$ kuralı $\neg (\exists x \, \varphi \to \varphi[y/x])$ verir ve birinci türetim $\exists x \, \varphi$ verir. Şimdi $\exists x \, \varphi$ üzerinde, $[\varphi]^1$ varsayımıyla ${\exists}\mathrm{E}$ kuralını kullanın. $\chi$ cümlesinden, $x$ terimiyle ${\forall}\mathrm{E}$ kuralı $\neg (\exists x \, \varphi \to \varphi)$ verir. $y$ yalnızca $\varphi$ içinde $x$'in serbest olduğu yerlerde geçtiği için $x$ terimi $y$ için yerine konabilirdir. $[\varphi]^1$ ile ikinci türetim $\bot$ verir. ${\exists}\mathrm{E}^1$ adımı $\bot$ sonucunu verir. Koşulu sağlanır, çünkü $x$ ne $\bot$ içinde ne de $\chi$ cümlesinde serbesttir.
:::

::: theorem thm:henk-witness-conservative (Tanıklar tutarlılığı korur)
$T$, $\mathcal{L}$ içinde tutarlı bir teori olsun. O zaman $T \cup W$, $\mathcal{L}^{+}$ içinde tutarlı bir teoridir. Ayrıca $\mathcal{L}$ dilinin her $\sigma$ cümlesi için $T \cup W \vdash \sigma$ ancak ve ancak $T \vdash \sigma$ ise doğrudur.
:::

::: proof
$T \cup W \vdash \bot$ ise, $w_i \in W$ olan bir sonlu $T \cup \{w_1, \dots, w_k\}$ kümesi $\bot$ türetir. $w_i$ cümlelerini, sabitlerinin aşamaları azalmayacak biçimde sıralayın: $w_i$, $\mathcal{L}_n$ dilinin $\mathcal{L}_{n - 1}$ içinde olmayan bir cümlesinin aksiyomuysa, sabiti $c_i$, $\mathcal{L}_{n + 1}$ içinde yenidir. O zaman $c_j$, $\mathcal{L}$ içinde olan $T$ içinde geçmez. $i < j$ için $w_i$ içinde de geçmez, çünkü $w_i$, bir $m \leq n$ için $\mathcal{L}_{m + 1}$ içindedir ve $c_i \neq c_j$ olur. $w_j$ aksiyomunun $\mathcal{L}_n$ içindeki $\varphi_j$ formülünde de geçmez. @lem:henk-one-witness ve $j$ üzerinde tümevarımla her $T \cup \{w_1, \dots, w_j\}$ kümesi tutarlıdır. $j = k$ durumu, $w_i$ cümlelerinin seçimiyle çelişir. Burada $T$, @cor:henk-new-constant sonucunun 2. maddesi gereğince başlangıçta $\mathcal{L}^{+}$ içinde tutarlıdır.

İkinci iddia için, $T \vdash \sigma$ zayıflatma ile $T \cup W \vdash \sigma$ verir. Tersine, $T \cup W \vdash \sigma$ ve $T \nvdash \sigma$ olsun. O zaman $T \cup \{\neg \sigma\}$, $\mathcal{L}$ içinde tutarlı bir teoridir, bu yüzden birinci iddia gereğince $T \cup \{\neg \sigma\} \cup W$ tutarlıdır. Ama bu küme $\sigma$ ve $\neg \sigma$ türetir ve bu bir çelişkidir.
:::

İkinci iddia, tanık aksiyomlarının $T$ üzerinde *korunumlu* olduğunu söyler: $T$ teorisinin yeni sabitler hakkında yeni şeyler ispatlamasına izin verirler, eski semboller hakkında ise yeni hiçbir şey ispatlatmazlar.

::: check chk:henk-witnesses
1. $\{P\}$ dilinde $\exists x \, (x = c_{\exists x \, P(x)})$ cümlesinin tanığını hangi aşama ilk olarak içerir? $\exists x \, \exists y \, (x \neq y)$ cümlesinin tanığını hangi aşama ilk olarak içerir?
2. $c$ sabiti $S$ içinde geçiyorsa @lem:henk-one-witness neden bozulur? $S = \{\neg P(c), \exists x \, P(x)\}$ alın.
3. @lem:henk-one-witness lemmasının ispatında $y$ değişkeni neden $\varphi$ içinde geçmemelidir? Yeni bir değişken yerine $y$ kullanarak $\varphi = \exists y \, (x \neq y)$ ile deneyin.
:::
