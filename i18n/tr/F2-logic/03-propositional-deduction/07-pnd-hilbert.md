---
title: Diğer ispat sistemleri
source: content/F2-logic/03-propositional-deduction/07-pnd-hilbert.md
source_hash: "58757dca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğal çıkarımın çok sayıda kuralı ve tek bir aksiyomu, yani varsayımı vardır. Daha eski türden bir ispat sisteminin ise çok sayıda aksiyomu ve tek bir kuralı vardır. G. Frege'nin 1879 tarihli *Begriffsschrift* adlı eseri, formülleri bir aksiyom listesinden modus ponens ile türetti [@frege1879]. Bu türden sistemlere D. Hilbert'in adı verilir. Bu kısım küçük bir sistem verir, onun çıkarım teoremini ispatlar ve onun doğal çıkarımla aynı formülleri türettiğini gösterir.

## Bir Hilbert sistemi

::: definition def:pnd-hilbert-system (Hilbert sistemi)
Bu kısımda formüller yalnızca değişkenlerden ve $\bot$ sembolünden, yalnızca $\to$ ile kurulur ve $\neg \varphi$, $\varphi \to \bot$ anlamına gelir. Aksiyomlar, şu üç şemanın bütün örnekleridir:
$$ \begin{aligned} &\mathrm{H1} \quad \varphi \to (\psi \to \varphi) \\ &\mathrm{H2} \quad (\varphi \to (\psi \to \chi)) \to ((\varphi \to \psi) \to (\varphi \to \chi)) \\ &\mathrm{H3} \quad \neg \neg \varphi \to \varphi \end{aligned} $$
Tek kural modus ponens'tir: $\varphi \to \psi$ ve $\varphi$ formüllerinden $\psi$ sonucu çıkar. Bir $\Gamma$ kümesinden bir Hilbert türetimi, $\varphi_1, \dots, \varphi_m$ formüllerinden oluşan sonlu bir listedir. Listedeki her $\varphi_i$, ya $\Gamma$'nın bir elemanıdır, ya bir aksiyomdur, ya da $j, k < i$ olmak üzere $\varphi_j$ ve $\varphi_k$ formüllerinden modus ponens ile çıkar. Burada modus ponens, $\varphi_j = \varphi_k \to \varphi_i$ olması demektir. $\Gamma$'dan çıkan bir Hilbert türetimi $\varphi$ ile bitiyorsa $\Gamma \vdash_{\mathrm{H}} \varphi$ yazarız. Böyle bir sisteme **Hilbert sistemi** (Hilbert system) denir.
:::

::: lean def:pnd-hilbert-system
:::

Bir Hilbert türetimi bir ağaç değil, bir listedir ve hiçbir şey kapatılmaz. Bir satır, kopyalanmadan birçok kez kullanılabilir. Bunun bedeli, küçük formüller için bile türetimlerin bulunmasının zor olmasıdır.

::: example ex:pnd-hilbert-identity (Özdeşlik)
@fig:pnd-hilbert içindeki resimde görülen beş satır $\vdash_{\mathrm{H}} \varphi \to \varphi$ olduğunu gösterir. 1. satır, $\psi = \varphi \to \varphi$ ve $\chi = \varphi$ alınarak H2'dir. 2. satır, $\psi = \varphi \to \varphi$ alınarak H1'dir. Modus ponens 3. satırı verir, 4. satır $\psi = \varphi$ alınarak H1'dir ve modus ponens 5. satırı verir. Doğal çıkarımda aynı formül tek adımda elde edilir.
:::

::: figure fig:pnd-hilbert {fig=f2-pnd-hilbert width=0.95}
$\varphi \to \varphi$ formülü, Hilbert sisteminde (solda) gerekçeleriyle beş satırda, doğal çıkarımda (sağda) ise ${\to}\mathrm{I}$ kuralının tek adımında. Şeklin programı, her aksiyom satırını şemasıyla, her modus ponens satırını da andığı iki satırla karşılaştırarak kontrol eder.
:::

## Çıkarım teoremi

${\to}\mathrm{I}$ kuralı, $\varphi$ varsayımından bir türetimi $\varphi \to \psi$ türetimine çevirir. Hilbert sisteminde böyle bir kural yoktur, ama aynı etkiyi tüm türetimleri ilgilendiren bir teoremle, yani **çıkarım teoremi** (deduction theorem) ile elde eder.

::: theorem thm:pnd-deduction (Çıkarım teoremi)
Her $\Gamma$ formül kümesi ve her $\varphi$, $\psi$ formülü için: ancak ve ancak $\Gamma \vdash_{\mathrm{H}} \varphi \to \psi$ ise $\Gamma \cup \{\varphi\} \vdash_{\mathrm{H}} \psi$ olur.
:::

::: proof
$\Gamma \vdash_{\mathrm{H}} \varphi \to \psi$ ise, $\varphi \to \psi$ türetimine $\varphi$ ve $\psi$ satırlarını ekleyin. İkincisi modus ponens ile çıkar. Bu, $\Gamma \cup \{\varphi\} \vdash_{\mathrm{H}} \psi$ sonucunu verir.

Tersine, $\psi_1, \dots, \psi_m$, $\Gamma \cup \{\varphi\}$ kümesinden bir Hilbert türetimi olsun. Her $i$ için $\Gamma \vdash_{\mathrm{H}} \varphi \to \psi_i$ olduğunu $i$ üzerinde güçlü tümevarımla gösteririz. Üç durum vardır.

1. $\psi_i = \varphi$. O zaman $\varphi \to \psi_i$, $\varphi \to \varphi$ olur ve @ex:pnd-hilbert-identity bunu hiçbir varsayım olmadan türetir.
2. $\psi_i$ bir aksiyom ya da $\Gamma$'nın bir elemanıdır. Şu üç satır, yani $\psi_i$, sonra H1 ile $\psi_i \to (\varphi \to \psi_i)$, sonra modus ponens ile $\varphi \to \psi_i$, $\varphi \to \psi_i$ formülünü $\Gamma$'dan türetir.
3. $\psi_i$, $j, k < i$ olmak üzere $\psi_j = \psi_k \to \psi_i$ ve $\psi_k$ formüllerinden çıkar. Tümevarım hipotezi gereğince $\Gamma \vdash_{\mathrm{H}} \varphi \to (\psi_k \to \psi_i)$ ve $\Gamma \vdash_{\mathrm{H}} \varphi \to \psi_k$ olur. İki türetimi art arda yazın, sonra H2'nin $(\varphi \to (\psi_k \to \psi_i)) \to ((\varphi \to \psi_k) \to (\varphi \to \psi_i))$ örneğini ve iki modus ponens adımını ekleyin. Son satır $\varphi \to \psi_i$ olur.

$i = m$ için bu, $\Gamma \vdash_{\mathrm{H}} \varphi \to \psi$ sonucunu verir.
:::

::: lean thm:pnd-deduction
:::

İspat bir algoritmadır: $\Gamma \cup \{\varphi\}$ kümesinden $m$ satırlık bir türetimi, $\Gamma$'dan $\varphi \to \psi$ türetimine çevirir ve examples/F2/nd içindeki `Deduce` fonksiyonu bunu uygular. 2. ve 3. durumlar her satır için üç satır ekler, 1. durum bir kez beş satır ekler. Böylece sonuç en çok $3m + 2$ satırlıktır (@exr:pnd-deduce-bound). H1 ile H2'nin aksiyom olmasının nedeni çıkarım teoremidir: 2. durum H1'e, 3. durum H2'ye, 1. durum ise ikisine birden ihtiyaç duyar.

## İki sistem uyuşur

Hilbert sistemini, doğal çıkarımın aynı formülleri içeren kısmıyla karşılaştırırız. Her formülü değişkenlerden ve $\bot$ sembolünden yalnızca $\to$ ile kurulmuş bir türetim, yalnızca ${\to}\mathrm{I}$, ${\to}\mathrm{E}$, ${\bot}\mathrm{E}$ ve RAA kurallarını kullanabilir. Bir yönde çeviri bir algoritmadır.

::: algorithm alg:pnd-hilbert-to-nd (Bir Hilbert türetiminden bir ağaca)
Girdi: $\Gamma$'dan bir $\varphi_1, \dots, \varphi_m$ Hilbert türetimi ve her satırın gerekçesi. Çıktı: her satır için bir $T_i$ ağacı.

1. $i = 1, \dots, m$ için:
2. $\varphi_i \in \Gamma$ ise: $T_i$, $0$ etiketli $\varphi_i$ yaprağı olsun
3. $\varphi_i$ bir aksiyom ise: $T_i$, onun için @ex:pnd-h1, @ex:pnd-h2 ya da @prop:pnd-double-negation önermesindeki türetim olsun
4. $\varphi_i$, $\varphi_j = \varphi_k \to \varphi_i$ ve $\varphi_k$ formüllerinden çıkıyorsa: $T_i$, öncülleri $T_j$ ve $T_k$ olan ${\to}\mathrm{E}$ olsun
5. $T_m$ ağacını döndürün
:::

Program algoritmayı satır satır izler. `axiomND` fonksiyonu 3. adımdaki üç türetimi kurar.

```go file=examples/F2/nd/hilbert.go region=hilbert-to-nd
nd := make([]*Derivation, len(lines))
for i, l := range lines {
    switch l.Why {
    case "hyp":
        nd[i] = &Derivation{Rule: "hyp", Labels: []int{0}, Concl: l.F}
    case "mp":
        nd[i] = &Derivation{Rule: "impE", Concl: l.F, Sub: []*Derivation{nd[l.From[0]], nd[l.From[1]]}}
    default:
        nd[i] = axiomND(Norm(l.F), l.Why)
    }
}
return nd[len(nd)-1]
```

::: theorem thm:pnd-hilbert-equivalent (İki sistem uyuşur)
$\Gamma$ ve $\varphi$, değişkenlerden ve $\bot$ sembolünden yalnızca $\to$ ile kurulmuş olsun. O zaman ancak ve ancak doğal çıkarımda, bütün formülleri aynı biçimde kurulmuş ve açık varsayımlarının formülleri $\Gamma$ içinde olan bir $\varphi$ türetimi varsa $\Gamma \vdash_{\mathrm{H}} \varphi$ olur.
:::

::: proof
$\varphi_1, \dots, \varphi_m$, $\Gamma$'dan bir Hilbert türetimi olsun. @alg:pnd-hilbert-to-nd algoritmasındaki $T_i$ ağacının, açık varsayımları $\gamma \in \Gamma$ olmak üzere $(\gamma, 0)$ ikilileri olan bir $\varphi_i$ türetimi olduğunu $i$ üzerinde güçlü tümevarımla gösteririz. $\Gamma$'nın bir elemanı için bu açıktır. Bir aksiyom için $T_i$, açık varsayımı olmayan bir türetimdir. Modus ponens için, tümevarım hipotezi gereğince $T_j$ ve $T_k$ türetimdir, ${\to}\mathrm{E}$ hiçbir şeyi kapatmaz ve $T_i$'nin açık varsayımları $T_j$ ile $T_k$'nin açık varsayımlarıdır. $T_i$'nin formülleri aksiyomların ve $\Gamma$'nın formüllerinden kurulur, yani değişkenlerden ve $\bot$ sembolünden yalnızca $\to$ ile kurulur.

Tersine, türetimler üzerinde tümevarımla (@lem:pnd-induction-derivations), böyle her $\psi$ türetimi $D$ ve $D$'nin açık varsayımlarının formüllerini içeren her $\Delta$ kümesi için $\Delta \vdash_{\mathrm{H}} \psi$ olduğunu gösteririz.

1. $D$, $\psi$ yaprağıdır. O zaman $\psi \in \Delta$ olur ve tek satırlık $\psi$ bir Hilbert türetimidir.
2. $D$, $\alpha \to \psi$ ve $\alpha$ formüllerinden ${\to}\mathrm{E}$ ile biter. İki öncülün açık varsayımları $\Delta$ içindedir, bu yüzden $\Delta \vdash_{\mathrm{H}} \alpha \to \psi$ ve $\Delta \vdash_{\mathrm{H}} \alpha$ olur ve modus ponens $\psi$ formülünü verir.
3. $D$, ${\to}\mathrm{I}^n$ ile biter, $\psi = \alpha \to \beta$. Yalnızca $(\alpha, n)$ ikilileri kapatıldığı için öncülün açık varsayımları $\Delta \cup \{\alpha\}$ içindedir. Böylece $\Delta \cup \{\alpha\} \vdash_{\mathrm{H}} \beta$ olur ve @thm:pnd-deduction, $\Delta \vdash_{\mathrm{H}} \alpha \to \beta$ sonucunu verir.
4. $D$, ${\bot}\mathrm{E}$ ile biter. O zaman $\Delta \vdash_{\mathrm{H}} \bot$ olur. H1'in $\bot \to (\neg \psi \to \bot)$ örneğini, yani $\bot \to \neg \neg \psi$ formülünü ekleyin. Modus ponens $\neg \neg \psi$ verir, H3 ve modus ponens de $\psi$ verir.
5. $D$, $\mathrm{RAA}^n$ ile biter. 3. durumdaki gibi $\Delta \cup \{\neg \psi\} \vdash_{\mathrm{H}} \bot$ olur, bu yüzden $\Delta \vdash_{\mathrm{H}} \neg \psi \to \bot$ olur ve bu, $\neg \neg \psi$ formülüdür. Sonra H3 ve modus ponens $\psi$ verir.

$\Delta = \Gamma$ ve $D$, $\varphi$ türetimi olduğunda bu, $\Gamma \vdash_{\mathrm{H}} \varphi$ sonucunu verir.
:::

::: lean thm:pnd-hilbert-equivalent
:::

@alg:pnd-hilbert-to-nd algoritmasındaki çeviri, iki kez kullanılan bir satır iki kez kopyalandığı için ağacı satır listesinden çok daha büyük yapabilir. Çıkarım teoremi üzerinden ters yön de listeyi uzatabilir: ${\to}\mathrm{I}$ kuralının her kullanımı listeyi üç katına çıkarır. @exr:pnd-hilbert-all alıştırması Hilbert sistemini daha fazla aksiyomla $\wedge$ ve $\vee$ sembollerine genişletir.

## Sekanslar

G. Gentzen, doğal çıkarımla aynı eserinde ispat sistemlerinin üçüncü bir biçimini, sekans hesabını getirdi [@gentzen1935]. Bir $\Gamma \Rightarrow \Delta$ sekansı, sonlu formül listelerinden oluşan bir ikilidir ve “$\Gamma$'nın bütün formülleri doğruysa $\Delta$'nın bir formülü doğrudur” diye okunur. Kuralları iki yana da işler: her bağlacın onu sola getiren bir kuralı ve onu sağa getiren bir kuralı vardır ve hiçbir kural bir bağlacı kaldırmaz. Yalnızca bir kural, kesme, bir formülü kaldırır: $\Gamma \Rightarrow \Delta, \varphi$ ve $\varphi, \Gamma \Rightarrow \Delta$ sekanslarından $\Gamma \Rightarrow \Delta$ sonucunu verir, tıpkı @prop:pnd-cut önermesinin doğal çıkarımda yaptığı gibi. Gentzen, her türetimin kesme olmadan yeniden yazılabileceğini ispatladı. O zaman bir türetimdeki her formül, sonucun bir formülünün alt formülüdür ve bu, önerme mantığında türetim aramasını sonlu yapar. F13 bu teoreme geri döner.

::: check chk:pnd-hilbert
1. $(p \to q) \to (r \to (p \to q))$ formülü hangi şemayla örtüşür?
2. @thm:pnd-deduction teoremini kullanarak $\varphi \to \psi, \psi \to \chi \vdash_{\mathrm{H}} \varphi \to \chi$ olduğunu gösterin.
3. @thm:pnd-hilbert-equivalent teoremi ve @sec:pnd-classical kısmı gereğince, $\neg \neg p \to p$ formülü H3 olmadan Hilbert sisteminde türetilebilir mi?
:::
