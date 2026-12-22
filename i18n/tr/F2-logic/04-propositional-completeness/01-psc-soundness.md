---
title: Sağlamlık
source: content/F2-logic/04-propositional-completeness/01-psc-soundness.md
source_hash: "3d070491"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğal çıkarımın her kuralı, doğruluk tablolarıyla uyumlu olacak biçimde seçildi. Bu kısımda bu gözlemi bir teoreme dönüştürüyoruz ve teoremi bazı formüllerin türetilemediğini ispatlamak için kullanıyoruz.

## Sağlamlık teoremi

Bölüm 3'teki gibi, bir türetim $\neg \varphi$ ifadesini $\varphi \to \bot$ olarak, $\varphi \leftrightarrow \psi$ ifadesini de $(\varphi \to \psi) \wedge (\psi \to \varphi)$ olarak okur. $\max(1 - a, 0) = 1 - a$ olduğu için bu biçimler her atamada aynı değerleri alır. Yani bu okuma hiçbir değeri değiştirmez ve yalnızca $\wedge$, $\vee$, $\to$ bağlaçlarını ve $\bot$ sabitini ele almamız yeter.

::: theorem thm:psc-soundness (Sağlamlık)
Her $\Gamma$ formül kümesi ve her $\varphi$ formülü için: $\Gamma \vdash \varphi$ ise $\Gamma \models \varphi$ olur.
:::

Türetimlerin doğru varsayımlardan yanlış bir sonuca asla götürmediğini söyleyen bu teoreme **sağlamlık teoremi** (soundness theorem) denir. İspatı, her türetim ve onun açık varsayımları hakkında daha güçlü bir iddiaya ihtiyaç duyar. Bir türetimin açık varsayımları bir öncülden sonuca geçerken değişebilir ve tümevarım bunları izlemelidir.

::: proof
Sonucu $\varphi$ ve açık varsayımlar kümesi $A$ olan bir $D$ türetimi için $P(D)$ şunu söylesin: $A$ içindeki bütün çiftlerin formüllerini sağlayan her $v$ doğruluk ataması $\varphi$'yi sağlar. Her $D$ için $P(D)$'yi türetimler üzerinde tümevarımla ispatlarız (@lem:pnd-induction-derivations). O zaman teorem çıkar: $D$, $\varphi$'yi $\Gamma$'dan türetiyorsa $A$'nın formülleri $\Gamma$ içindedir, bu yüzden $\Gamma$'yı sağlayan her $v$ onları sağlar ve dolayısıyla $\overline{v}(\varphi) = 1$ olur.

Tek düğümü $\varphi$ olan bir türetimde $A = \{(\varphi, n)\}$ olur ve $P$ geçerlidir. Şimdi $D$ bir kuralla bitsin, $D_1, \dots, D_k$ onun öncüllerinin türetimleri ve $A_1, \dots, A_k$ bunların açık varsayımları olsun, ayrıca her $D_i$ için $P$ geçerli olsun. $A$'nın formüllerini sağlayan bir $v$ ataması seçelim. Kuralın hiçbir şeyi kapatmadığı her öncül için $A_i \subseteq A$ olur, bu yüzden $v$, $A_i$'nin formüllerini sağlar ve öncül $v$ altında doğrudur. Her kuralı kontrol ederiz.

1. ${\wedge}\mathrm{I}$, ${\wedge}\mathrm{E}$, ${\vee}\mathrm{I}$ ve ${\to}\mathrm{E}$ hiçbir şeyi kapatmaz. Öncülleri $v$ altında doğrudur ve doğruluk tabloları sonucu verir: $a = b = 1$ iken $\min(a, b) = 1$; $\min(a, b) = 1$ iken $a = 1$; $a = 1$ iken $\max(a, b) = 1$; $a = 1$ ve $\max(1 - a, b) = 1$ iken $b = 1$.
2. ${\bot}\mathrm{E}$. Öncülü $\bot$, $v$ altında doğru olurdu ve bu imkânsızdır. Yani hiçbir $v$, $A$'nın formüllerini sağlamaz ve $P(D)$ geçerlidir.
3. Sonucu $\varphi \to \psi$ olan ${\to}\mathrm{I}^n$. $\overline{v}(\varphi) = 0$ ise $\overline{v}(\varphi \to \psi) = 1$ olur. $\overline{v}(\varphi) = 1$ ise $A_1 \subseteq A \cup \{(\varphi, n)\}$ olduğu için $v$, $A_1$'in formüllerini sağlar. $P(D_1)$ ile $\overline{v}(\psi) = 1$ olur, dolayısıyla $\overline{v}(\varphi \to \psi) = 1$ olur.
4. Öncülleri $\varphi \vee \psi$, $\chi$ ve $\chi$ olan ${\vee}\mathrm{E}^{m, n}$. İlk öncül hiçbir şeyi kapatmaz, bu yüzden $\overline{v}(\varphi \vee \psi) = 1$ olur. Diyelim ki $\overline{v}(\varphi) = 1$. O zaman $v$, $A_2 \subseteq A \cup \{(\varphi, m)\}$ kümesinin formüllerini sağlar ve $P(D_2)$ bize $\overline{v}(\chi) = 1$ verir. $\overline{v}(\psi) = 1$ durumu aynı biçimde $D_3$'ü kullanır.
5. Sonucu $\varphi$ olan $\mathrm{RAA}^n$. $\overline{v}(\varphi) = 0$ ise $\overline{v}(\neg \varphi) = 1$ olur ve $v$, $A_1 \subseteq A \cup \{(\neg \varphi, n)\}$ kümesinin formüllerini sağlar. $P(D_1)$ ile $\overline{v}(\bot) = 1$ olur ve bu imkânsızdır. Yani $\overline{v}(\varphi) = 1$ olur.

Böylece her durumda $P(D)$ geçerlidir.
:::

::: lean thm:psc-soundness
:::

${\to}\mathrm{I}$ durumu, iddianın neden yalnızca $\Gamma$ hakkında değil, açık varsayımlar hakkında da konuşması gerektiğini gösterir. Türetimin içinde $\psi$ öncülü ek $\varphi$ varsayımına bağlıdır ve $v$ altında doğru olmak zorunda değildir. Tümevarım, varsayımı yapraktan onu kapatan kurala kadar izler.

## Bir formülün türetilemediğini göstermek

Sağlamlık, bütün türetimler hakkındaki bir soruyu tek bir atama hakkındaki bir soruya çevirir. $\Gamma \nvdash \varphi$ olduğunu ispatlamak için türetimleri listeleyemeyiz, çünkü sonsuz sayıda türetim vardır. Ama $\Gamma$'yı sağlayan ve $\varphi$'ye $0$ değerini veren bir $v$ ataması bulursak $\Gamma \not\models \varphi$ olur ve sağlamlık bize $\Gamma \nvdash \varphi$ verir. Böyle bir $v$, bir *karşı modeldir*.

::: example ex:psc-converse (Türetilemeyen bir karşıt önerme)
$p$, $p \to q$ ve $q$'dan türetilebilir mi? Türkçe okunduğunda bu, “yağmur yağarsa sokak ıslanır; sokak ıslak; öyleyse yağmur yağıyor” adımıdır ve geçerli değildir. $v(p) = 0$, $v(q) = 1$ ataması $p \to q$ ve $q$'ya $1$, $p$'ye $0$ değerini verir. Yani $p \to q, q \not\models p$ olur ve sağlamlıkla $p \to q, q \nvdash p$ olur. @fig:psc-countermodel tabloyu gösteriyor, karşı model üçüncü satırdadır.
:::

::: figure fig:psc-countermodel {fig=f2-psc-countermodel width=0.7}
İki varsayım $p \to q$ ve $q$ ile $p$ sonucunun tablosu. İki varsayımın da $1$ değerini aldığı satırlarda, bir sonuç olması için sonucun $1$ değerini alması gerekir. İşaretli $p = 0$, $q = 1$ satırı bunu bozar. Bu bir karşı modeldir ve sağlamlıkla $p \to q$ ve $q$'dan $p$'nin hiçbir türetimi yoktur.
:::

Aynı yöntem, Bölüm 3'ün kurallarının hiçbir varsayım olmadan $\bot$'u türetemeyeceğini de ispatlar: her atama $\bot$'a $0$ değerini verir. Bir karşı model, türetilemezliğin kısa bir sertifikasıdır, tıpkı bir türetimin türetilebilirliğin sertifikası olması gibi. Bir program karşı modeli arayarak bulur. Bölüm 2'nin araçlarıyla $\Gamma \cup \{\neg \varphi\}$ kümesinin sağlanabilir olup olmadığını sorar (@prop:plf-consequence-unsat).

::: algorithm alg:psc-countermodel (Karşı model araması)
Girdi: sonlu bir $\Gamma$ formül kümesi ve bir $\varphi$ formülü. Çıktı: $\Gamma$'yı sağlayan ve $\overline{v}(\varphi) = 0$ olan bir $v$ ataması ya da $\Gamma \models \varphi$ cevabı.

1. $C \gets$ $\Gamma$'nın her formülünün ve $\neg \varphi$'nin Tseitin dönüşümünün tümceleri; yeni değişkenler formülden formüle farklıdır
2. $C$ üzerinde DPLL çalıştırın; $C$ sağlanamaz diye bildirirse “$\Gamma \models \varphi$” döndürün
3. değilse, sağlayan atamanın $\Gamma$ ve $\varphi$ değişkenleri üzerindeki değerlerini döndürün
:::

Tseitin dönüşümü sağlanabilirliği korur (@prop:bool-tseitin) ve farklı formüllerin tümceleri yalnızca formüllerin değişkenlerini paylaşır. Bu yüzden ancak ve ancak $\Gamma \cup \{\neg \varphi\}$ sağlanabilirse $C$ sağlanabilirdir. examples/F2/sat paketi, algoritmayı Bölüm 2'nin `Tseitin` ve `DPLL` fonksiyonlarıyla uygular:

```go file=examples/F2/sat/countermodel.go region=countermodel
var vs Vars
var c CNF
for _, g := range gamma {
    c = append(c, Tseitin(g, &vs)...)
}
c = append(c, Tseitin(formula.Neg(phi), &vs)...)
v, ok := DPLL(c, len(vs.Names), &Stats{})
if !ok {
    return nil, false // Γ ∪ {¬φ} is unsatisfiable, so Γ ⊨ φ
}
a := formula.Assignment{}
for k, name := range vs.Names {
    if name[0] != '_' { // skip the new variables of the Tseitin transformation
        a[name] = v[k+1]
    }
}
return a, true
```

Paketin testleri `Countermodel` fonksiyonunu F1, Bölüm 1'in totolojileri üzerinde çalıştırır ve orada karşı model bulamaz, rastgele $\Gamma$, $\varphi$ çiftleri üzerinde de doğruluk tablosuyla uyuşur. “$\Gamma \models \varphi$” döndürdüğünde bir türetimin var olduğunu @sec:psc-completeness gösterir. Program onu kurmaz.

## Üç değerli bir tablo

Bölüm 3, Peirce yasasının her türetiminin RAA kullandığını (@prop:pnd-peirce) ve $p \vee \neg p$ için sezgici bir türetim olmadığını iddia etti. $0$ ve $1$ değerleriyle sağlamlık bunu gösteremez, çünkü bu formüller totolojidir. Değerleri değiştiririz. $0 < \tfrac{1}{2} < 1$ üç değerini alalım ve bunlar üzerinde fonksiyonlar tanımlayalım:
$$ a \wedge b = \min(a, b), \qquad a \vee b = \max(a, b), \qquad a \to b = \begin{cases} 1 & \text{eğer } a \leq b, \\ b & \text{eğer } a > b, \end{cases} \qquad \bot = 0. $$
$0$ ve $1$ üzerinde bunlar Bölüm 1'in doğruluk tablolarıdır. $\neg a = a \to 0$ ile $\neg 0 = 1$ ve $\neg \tfrac{1}{2} = \neg 1 = 0$ elde ederiz. Üç değerli bir $w$ ataması her değişkene üç değerden birini verir ve @thm:plf-valuation-extension teoremindeki gibi bu fonksiyonlarla bütün formüllere genişler. $\varphi$'nin değerini $\overline{w}(\varphi)$ ile yazarız.

::: proposition prop:psc-peirce-not-intuitionistic (Üç değer ve sezgici mantık)
$D$, sonucu $\varphi$ ve açık varsayımları $A$ olan sezgici bir türetim olsun. Her üç değerli $w$ ataması için $\overline{w}(\varphi) \geq \min \{\overline{w}(\chi) : (\chi, n) \in A\}$ olur; boş kümenin minimumu $1$'dir. Özellikle $\vdash_{\mathrm{i}} \varphi$ ise her $w$ için $\overline{w}(\varphi) = 1$ olur. Yani
$$ p \vee \neg p, \qquad \neg \neg p \to p, \qquad ((p \to q) \to p) \to p $$
formüllerinin hiçbiri RAA olmadan türetilemez.
:::

::: proof
Üç değer hakkındaki iki olgu ispatı taşır. Birincisi, her $a$, $b$, $c$ için: ancak ve ancak $c \leq (a \to b)$ ise $\min(c, a) \leq b$ olur. $a \leq b$ ise iki taraf da geçerlidir. $a > b$ ise sağ taraf $c \leq b$ der ve $a > b$ olduğu için, ancak ve ancak $c \leq b$ ise $\min(c, a) \leq b$ olur. İkincisi, herhangi sayılarda olduğu gibi $\min(c, \max(a, b)) = \max(\min(c, a), \min(c, b))$ olur.

$A$'nın formüllerinin değerlerinin minimumunu $m(A)$ ile yazalım. $\overline{w}(\varphi) \geq m(A)$ iddiasını, @thm:psc-soundness ispatındaki gibi $D$ üzerinde tümevarımla ispatlarız. Tek düğümlü bir türetim açıktır. ${\wedge}\mathrm{I}$, ${\wedge}\mathrm{E}$ ve ${\vee}\mathrm{I}$ için iddia $\min$ ve $\max$ özelliklerinden çıkar. ${\to}\mathrm{E}$ için birinci olgu $c = (a \to b)$ ile $\min(a \to b, a) \leq b$ verir. ${\bot}\mathrm{E}$ için $m(A) \leq \overline{w}(\bot) = 0$ olur, yani $m(A) = 0$. Sonucu $\varphi \to \psi$ olan ${\to}\mathrm{I}^n$ için: $A_1 \subseteq A \cup \{(\varphi, n)\}$ olduğundan $\min(m(A), \overline{w}(\varphi)) \leq m(A_1) \leq \overline{w}(\psi)$ olur ve birinci olgu $m(A) \leq \overline{w}(\varphi \to \psi)$ verir. ${\vee}\mathrm{E}$ için $m = m(A)$ olsun. O zaman $m \leq \max(\overline{w}(\varphi), \overline{w}(\psi))$ olur ve diğer iki öncülle $\min(m, \overline{w}(\varphi)) \leq \overline{w}(\chi)$ ve $\min(m, \overline{w}(\psi)) \leq \overline{w}(\chi)$ olur. İkinci olgu $m = \min(m, \max(\overline{w}(\varphi), \overline{w}(\psi))) \leq \overline{w}(\chi)$ verir.

Şimdi $w(p) = \tfrac{1}{2}$ ve $w(q) = 0$ olsun. O zaman $\overline{w}(p \vee \neg p) = \max(\tfrac{1}{2}, 0) = \tfrac{1}{2}$ ve $\overline{w}(\neg \neg p \to p) = (1 \to \tfrac{1}{2}) = \tfrac{1}{2}$ olur. Peirce yasası için $p \to q = 0$ olduğundan $(p \to q) \to p = 1$ olur ve bütün formülün değeri $1 \to \tfrac{1}{2} = \tfrac{1}{2}$ olur. Üçünün hiçbiri $1$ değerini almaz.
:::

::: lean prop:psc-peirce-not-intuitionistic
:::

İspatın bozulduğu yer RAA kuralıdır ve bozulmak zorundadır, çünkü RAA üç formülü de türetir. $\neg \neg p \to p$ türetiminde RAA, $p$'yi $\neg \neg p$ ve $\neg p$'den $\bot$ türeten bir türetimden çıkarır. $w(p) = \tfrac{1}{2}$ altında $\neg p$ varsayımı $0$ değerini alır, bu yüzden öncül için iddia yalnızca $0 \geq 0$ der. Ama $p$ sonucunun tek açık varsayımı $1$ değerli $\neg \neg p$'dir ve $p$'nin değeri $\tfrac{1}{2}$'dir. @fig:psc-three-valued hesapları veriyor. Üç değer küçük bir Heyting cebiri oluşturur ve ispat, bu üç değerin yerine her Heyting cebiriyle işler. Kripke modelleri, sezgici mantığın türetmediği bütün formüller için aynı işi görür [@vandalen2013].

::: figure fig:psc-three-valued {fig=f2-psc-three-valued width=0.95}
Solda: $0$, $\tfrac{1}{2}$ ve $1$ değerleri üzerinde $a \to b$ tablosu. Dört köşe girdisi klasik tablodur. Sağda: @prop:psc-peirce-not-intuitionistic önermesindeki üç formülün $w(p) = \tfrac{1}{2}$, $w(q) = 0$ altındaki değerleri, içten dışa doğru hesaplanmıştır. Her formül $1$ ile değil, $\tfrac{1}{2}$ değeriyle biter.
:::

::: check chk:psc-soundness
1. $p \vee q \nvdash p \wedge q$ olduğunu gösteren bir karşı model bulun.
2. @thm:psc-soundness ispatında hangi durum, $\bot$'un her atama altında yanlış olmasını kullanır?
3. $\neg \neg (p \vee \neg p)$ ifadesinin $w(p) = \tfrac{1}{2}$ altındaki değerini hesaplayın. Sonuç, Bölüm 3'teki $\vdash_{\mathrm{i}} \neg \neg (p \vee \neg p)$ ile uyuşuyor mu?
:::
