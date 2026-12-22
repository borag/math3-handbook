---
title: Eksiklik teoremleri
source: content/F2-logic/11-incompleteness/06-inc-statements.md
source_hash: "eb3d5896"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda $T$, $\mathcal{L}_A$ dilinde iki özelliği olan bir teoridir. Birincisi, $T$ içinde $\mathsf{Q}$ bulunur: $\mathsf{Q}$'nun her aksiyomu $T$'nin bir teoremidir. İkincisi, $T$'nin aksiyomlar kümesi karar verilebilirdir. Hem $\mathsf{Q}$ hem de $\mathsf{PA}$ bu özelliklere sahiptir. @prop:inc-derivation-check ve @prop:inc-representability içindeki madde 2 gereğince, bir formül $T$'den yapılan türetimleri $\mathsf{Q}$ içinde temsil eder.

::: definition def:inc-provability-predicate (İspatlanabilirlik yüklemi, $\omega$-tutarlılık)
1. $\mathrm{Prf}_T(x, y)$, $\mathsf{Q}$ içinde şu $(n, m)$ ikililerinin kümesini temsil eden bir formül olsun: $n$, Gödel numarası $m$ olan cümlenin, bütün açık varsayımları $T$ içinde olan bir türetimini kodlar. $\mathrm{Prov}_T(y) = \exists x \, \mathrm{Prf}_T(x, y)$ formülüne $T$'nin **ispatlanabilirlik yüklemi** (provability predicate) denir.
2. $T \vdash \exists x \, \varphi(x)$ ve her $n \in \mathbb{N}$ için $T \vdash \neg \varphi(\bar{n})$ olacak şekilde bir $\varphi(x)$ formülü yoksa $T$ teorisi *$\omega$-tutarlıdır*.
:::

Her $\sigma$ cümlesi için $T \vdash \sigma$ ancak ve ancak $\sigma$'nın $T$'den bir türetimi varsa, dolayısıyla ancak ve ancak $\mathfrak{N} \models \mathrm{Prov}_T[\ulcorner \sigma \urcorner]$ ise geçerlidir. $T$ teorisinin kendisi bunun bir kısmını görür:

- $T \vdash \sigma$ ise $\mathsf{Q} \vdash \mathrm{Prov}_T(\overline{\ulcorner \sigma \urcorner})$ olur: $n$, $\sigma$'nın bir türetiminin kodu olsun, böylece $\mathsf{Q} \vdash \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner \sigma \urcorner})$ olur ve ${\exists}\mathrm{I}$ uygulanır;
- $T \nvdash \sigma$ ise her $n \in \mathbb{N}$ için $\mathsf{Q} \vdash \neg \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner \sigma \urcorner})$ olur, çünkü hiçbir $n$, $\sigma$'nın bir türetimini kodlamaz.

İkinci madde $\mathsf{Q} \vdash \neg \mathrm{Prov}_T(\overline{\ulcorner \sigma \urcorner})$ sonucunu vermez. Her $n$ için ayrı bir ispat verir ve $\omega$-tutarlılık, $T$'nin ters varlıksal cümleyi ispatlamasını engelleyen koşuldur. $\omega$-tutarlı bir teori tutarlıdır: tutarsız bir teori $\exists x \, (x = x)$ cümlesini ve her $\neg (\bar{n} = \bar{n})$ cümlesini ispatlar. Aksiyomları $\mathfrak{N}$ içinde doğru olan her teori, sağlamlık gereğince $\omega$-tutarlıdır: $T \vdash \exists x \, \varphi(x)$ ise bir $n$ için $\mathfrak{N} \models \varphi[n]$ olur ve bu durumda $T \nvdash \neg \varphi(\bar{n})$ olur.

## Birinci teorem

Köşegen lemması $\neg \mathrm{Prov}_T(y)$ formülüne uygulanınca şu özelliği taşıyan bir $G_T$ cümlesi verir:
$$ \mathsf{Q} \vdash G_T \leftrightarrow \neg \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner}) . $$
$G_T$ cümlesi “Ben $T$ içinde ispatlanamam” der. Bu, doğruluğun yerine ispatlanabilirliğin konduğu @sec:inc-tarski içindeki yalancı cümledir. Doğruluk tanımlanamaz, bu yüzden yalancı yöntemi bir çelişki verdi. İspatlanabilirlik tanımlanabilir, bu yüzden aynı yöntem $T$'nin karar vermediği bir cümle verir.

::: theorem thm:inc-first (Gödel'in birinci eksiklik teoremi)
$T$, $\mathcal{L}_A$ dilinde $\mathsf{Q}$'yu içeren ve aksiyomlar kümesi karar verilebilir olan bir teori olsun.

1. $T$ tutarlıysa $T \nvdash G_T$ olur ve $\mathfrak{N} \models G_T$ olur.
2. $T$ $\omega$-tutarlıysa $T \nvdash \neg G_T$ olur.

Dolayısıyla bu türden $\omega$-tutarlı bir teori tam değildir.
:::

::: proof
$T$, $\mathsf{Q}$'yu içerdiği için $T \vdash G_T \leftrightarrow \neg \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$.

1. $T \vdash G_T$ olsun. Yukarıdaki birinci madde gereğince $\mathsf{Q} \vdash \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$, yani $T$ bunu ispatlar. $T \vdash G_T$ ve iki yönlü koşullu önermeden $T \vdash \neg \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$ elde ederiz. Demek ki $T$ tutarsızdır. Şimdi $T$ tutarlı olsun. O zaman $T \nvdash G_T$ olur, dolayısıyla ikinci madde gereğince her $n$ için $\mathsf{Q} \vdash \neg \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner G_T \urcorner})$ olur. Bu cümleler $\mathfrak{N}$ içinde doğrudur, çünkü $\mathfrak{N} \models \mathsf{Q}$ ve $\mathbb{N}$'nin her elemanı bir sayı teriminin değeridir. Böylece $\mathfrak{N} \models \neg \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$ olur ve iki yönlü koşullu önerme ile sağlamlıktan $\mathfrak{N} \models G_T$ çıkar.
2. $T \vdash \neg G_T$ olsun. $T$ tutarlıdır, bu yüzden madde 1 gereğince $T \nvdash G_T$ olur ve her $n$ için $T \vdash \neg \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner G_T \urcorner})$ olur. $T \vdash \neg G_T$ ve iki yönlü koşullu önermeden $T \vdash \exists x \, \mathrm{Prf}_T(x, \overline{\ulcorner G_T \urcorner})$ elde ederiz. $\varphi(x) = \mathrm{Prf}_T(x, \overline{\ulcorner G_T \urcorner})$ alınırsa bu, $T$'nin $\omega$-tutarlı olmadığını gösterir.
:::

Bu sonuca birinci **eksiklik teoremi** (incompleteness theorem) denir. @fig:inc-goedel-sentence ispatın iki durumunu gösteriyor. $\mathsf{PA}$ teorisi $\mathfrak{N}$ içinde doğrudur, bu yüzden $\omega$-tutarlıdır ve $G_{\mathsf{PA}}$, $\mathsf{PA}$'nın karar vermediği, aritmetiğin doğru bir cümlesidir. Aksiyomlar kümesi karar verilebilir kaldığı sürece, $\mathsf{PA}$'nın doğru aksiyomlarla her genişlemesi için aynısı geçerlidir.

::: figure fig:inc-goedel-sentence {fig=f2-inc-goedel-sentence width=0.95}
@thm:inc-first teoreminin iki durumu. Solda: $G_T$'nin bir türetiminin $n$ kodu vardır, bu yüzden $T$ hem $\mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$ cümlesini hem de onun değillemesini ispatlar ve $T$ tutarsızdır. Sağda: $\neg G_T$'nin bir türetimi $T$'ye $\exists x \, \mathrm{Prf}_T(x, \overline{\ulcorner G_T \urcorner})$ cümlesini ispatlatır, oysa $T$ her $n$ için $\mathrm{Prf}_T(\bar{n}, \overline{\ulcorner G_T \urcorner})$ cümlesini çürütür ve $T$ $\omega$-tutarlı değildir.
:::

İspat, $\mathrm{Diag}$ ve $\mathrm{Prf}_T$ formülleri için ispatsız verilen tek bir sonucu kullanır: @prop:inc-representability. Geri kalan her şey bu bölümde ispatlanır. Madde 2 $\omega$-tutarlılığa ihtiyaç duyar ve cümleyi değiştirmek bu koşulu ortadan kaldırır. $\mathrm{Neg}(y, w)$, $\ulcorner \varphi \urcorner \mapsto \ulcorner \neg \varphi \urcorner$ hesaplanabilir fonksiyonunu $\mathsf{Q}$ içinde temsil eden bir formül olsun ve $z \leq x$, $\exists v \, (v + z = x)$ ifadesinin yerine geçsin. Köşegen lemması şu özelliği taşıyan bir $R_T$ cümlesi verir:
$$ \mathsf{Q} \vdash R_T \leftrightarrow \forall x \, \Bigl( \mathrm{Prf}_T(x, \overline{\ulcorner R_T \urcorner}) \to \exists z \, \bigl( z \leq x \wedge \exists w \, (\mathrm{Neg}(\overline{\ulcorner R_T \urcorner}, w) \wedge \mathrm{Prf}_T(z, w)) \bigr) \Bigr) . $$
Bu cümle şöyle der: “Ben ispatlanabilirsem, değillememin kodu daha büyük olmayan bir ispatı vardır.” Bu cümleyi J. Barkley Rosser buldu [@rosser1936].

::: corollary cor:inc-rosser (Rosser teoremi, ispatsız)
$T$, $\mathcal{L}_A$ dilinde $\mathsf{Q}$'yu içeren ve aksiyomlar kümesi karar verilebilir olan tutarlı bir teori olsun. O zaman $T \nvdash R_T$ ve $T \nvdash \neg R_T$ olur. Dolayısıyla $T$ tam değildir.
:::

İspat, @thm:inc-first teoreminin ispatını izler ve kodların karşılaştırılması $\omega$-tutarlılığın yerini alır. @exr:inc-rosser bunu ister.

## İkinci teorem

$T$'nin tutarlılığı türetimler hakkında bir önermedir, bu yüzden aritmetikte bir cümlesi vardır. $\bot$ formülünün numarası @ex:inc-codes gereğince $\ulcorner \bot \urcorner = 4$'tür. Şöyle tanımlayalım:
$$ \mathrm{Con}_T = \neg \mathrm{Prov}_T(\bar{4}) , $$
bu cümle “$T$'den yapılan hiçbir türetim $\bot$ ile bitmez” der. Bu cümle $\mathfrak{N}$ içinde ancak ve ancak $T$ tutarlıysa doğrudur. İkinci teorem, $T$'nin $\mathrm{Con}_T$ cümlesini ispatlayamayacağını söyler. İspatı, birinci teoremin madde 1'ini $T$'nin içinde biçimselleştirir ve bunun için $\mathrm{Prov}_T$ hakkında üç olguya ihtiyaç vardır.

::: proposition prop:inc-derivability-conditions (Türetilebilirlik koşulları, ispatsız)
$T$, $\mathcal{L}_A$ dilinde $\mathsf{PA}$'yı içeren ve aksiyomlar kümesi karar verilebilir olan bir teori olsun. @def:inc-provability-predicate içindeki gibi öyle bir $\mathrm{Prf}_T$ formülü vardır ki bütün $\varphi$ ve $\psi$ cümleleri için şunlar geçerlidir:

- D1: $T \vdash \varphi$ ise $T \vdash \mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner})$;
- D2: $T \vdash \mathrm{Prov}_T(\overline{\ulcorner \varphi \to \psi \urcorner}) \to \bigl( \mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner}) \to \mathrm{Prov}_T(\overline{\ulcorner \psi \urcorner}) \bigr)$;
- D3: $T \vdash \mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner}) \to \mathrm{Prov}_T(\overline{\ulcorner \mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner}) \urcorner})$.
:::

D1, $\mathrm{Prf}_T$'nin her seçimi için yukarıdaki birinci maddedir. D2, $T$'nin ${\to}\mathrm{E}$ kuralını bildiğini söyler: iki türetimi tek türetimde birleştirir. D3, $T$'nin D1'i bildiğini söyler ve zor kısım budur. $\mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner})$ cümlesi bir $\Sigma_1$ cümlesine denktir ve D3'ün ispatı, @sec:pa-proves içindeki, $\mathsf{Q}$'nun her doğru $\Sigma_1$ cümlesini ispatladığı yöntemi $\mathsf{PA}$ içinde yürütür. D2 ve D3, @prop:inc-representability ispatının @prop:inc-derivation-check programından kurduğu $\mathrm{Prf}_T$ formülü için geçerlidir ve aynı kümeyi temsil eden başka formüller için geçersiz olabilir. [@smith2013] bu üç koşulu ve ispatlarını tartışır.

::: theorem thm:inc-second (Gödel'in ikinci eksiklik teoremi)
$T$, $\mathcal{L}_A$ dilinde $\mathsf{PA}$'yı içeren ve aksiyomlar kümesi karar verilebilir olan tutarlı bir teori olsun ve $\mathrm{Prf}_T$, @prop:inc-derivability-conditions önermesindeki gibi olsun. O zaman $T \nvdash \mathrm{Con}_T$ olur.
:::

::: proof
$\mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$ cümlesine $P$ diyelim, böylece $T \vdash G_T \leftrightarrow \neg P$ olur. $T \vdash P \to \mathrm{Prov}_T(\bar{4})$ olduğunu gösteririz. $T \vdash G_T \to \neg P$ ifadesinden, Bölüm 3'teki kurallarla $T \vdash G_T \to (P \to \bot)$ elde ederiz. D1, $T \vdash \mathrm{Prov}_T(\overline{\ulcorner G_T \to (P \to \bot) \urcorner})$ verir ve D2 iki kez kullanılınca şu elde edilir:
$$ T \vdash P \to \bigl( \mathrm{Prov}_T(\overline{\ulcorner P \urcorner}) \to \mathrm{Prov}_T(\bar{4}) \bigr) . $$
D3, $\varphi = G_T$ için $T \vdash P \to \mathrm{Prov}_T(\overline{\ulcorner P \urcorner})$ verir. İkisi birlikte $T \vdash P \to \mathrm{Prov}_T(\bar{4})$ verir. Karşıt terslerini alalım: $T \vdash \mathrm{Con}_T \to \neg P$, dolayısıyla $T \vdash \mathrm{Con}_T \to G_T$. $T \vdash \mathrm{Con}_T$ olsaydı $T \vdash G_T$ olurdu ve bu, @thm:inc-first içindeki madde 1 ile çelişirdi.
:::

İspat, birinci teoremin madde 1'inin, yani “$T$ tutarlıysa $T \nvdash G_T$” önermesinin $T$'nin içinde yürütülmesidir. $G_T$ ispatlanamaz olduğunu söylediği için bu, $T \vdash \mathrm{Con}_T \to G_T$ verir ve $\mathrm{Con}_T$ bir teorem olamaz. Özel olarak $\mathsf{PA}$, $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlamaz ve $\mathsf{PA} \cup \{\neg \mathrm{Con}_{\mathsf{PA}}\}$ teorisi tutarlıdır.

::: check chk:inc-statements
1. $\mathsf{PA} \nvdash \neg G_{\mathsf{PA}}$ sonucunun @thm:inc-first içindeki madde 2'den çıktığını gösterin.
2. $T = \mathsf{Q} \cup \{G_{\mathsf{Q}}\}$ teorisi $\mathsf{Q}$'yu içerir, aksiyomlar kümesi karar verilebilirdir ve $T \vdash G_{\mathsf{Q}}$. @thm:inc-first teoremini $T$'ye uygulayın. $T$ hangi cümleye karar vermez?
3. $T$ tutarsız olsun. $T \vdash G_T$ ve $T \vdash \mathrm{Con}_T$ olduğunu gösterin. İki teoremin hangi hipotezi bu durumu dışarıda bırakır?
:::
