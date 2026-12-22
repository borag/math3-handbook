---
title: Oluşum ağaçları ve tek türlü okunabilirlik
source: content/F2-logic/01-propositional-formulas/02-plf-unique-readability.md
source_hash: "dd2231c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$p \wedge q \vee r$ ifadesini parantezsiz yazın. Bu ifade $((p \wedge q) \vee r)$ anlamına da gelebilir, $(p \wedge (q \vee r))$ anlamına da. $p$ değeri 0 ve $r$ değeri 1 olduğunda bu iki formül farklı değerler alır: birincisi 1, ikincisi 0 olur. Bir dizginin iki anlamı olan bir dil mantık için işe yaramaz. @def:plf-formula tanımındaki parantezler bunu önlemek için vardır. Bu kısım parantezlerin bunu gerçekten önlediğini ispatlar: her formül tek bir biçimde okunabilir.

## Oluşum ağaçları

Bir formülün okunuşu bir ağaçtır. Kök, en son uygulanan bağlacı taşır ve altındaki alt ağaçlar parçaların okunuşlarıdır.

::: definition def:plf-formation-tree (Oluşum ağacı)
**Oluşum ağacı** (formation tree), her düğümün bir etiketi olduğu ve çocuklarının soldan sağa sıralandığı sonlu bir köklü ağaçtır ve şöyle kurulur. Bir yaprağın etiketi bir değişken ya da $\bot$ olur. $\neg$ etiketli bir düğümün bir çocuğu vardır. İkili bir bağlaçla etiketlenmiş bir düğümün iki çocuğu vardır: bir sol, bir sağ. *Ağacın dizgisi* aşağıdan yukarıya tanımlanır. Bir yaprak kendi etiketini verir. Çocuğunun dizgisi $\psi$ olan bir $\neg$ düğümü $\neg \psi$ verir. Çocuklarının dizgileri $\psi$ ve $\chi$ olan bir $\circ$ düğümü $(\psi \circ \chi)$ verir.
:::

::: lean def:plf-formation-tree
:::

Bir oluşum ağacının dizgisi bir formüldür. Her formül de bir oluşum ağacının dizgisidir: bir kuruluş dizisini izleyin ve her dizgi için ağacı, önceki dizgilerin ağaçlarından kurun. @fig:plf-opening içindeki resim $((p \wedge q) \to \neg r)$ formülünün ağacını gösterir. Soru, bir formülün iki farklı ağacın dizgisi olup olamayacağıdır. Parantez olmadan $p \wedge q \vee r$ ifadesinin iki okunuşu böyle iki ağaçtır. Parantezlerle bu olamaz.

## Parantezleri saymak

Bir $\sigma$ dizgisi için $c(\sigma)$, $\sigma$ içindeki sol parantez sayısından sağ parantez sayısının çıkarılmasıyla bulunan sayı olsun. Bir formülü soldan sağa okuyun ve bu sayıyı tutun. @fig:plf-parenthesis-count içindeki resim, bir formül boyunca bu sayıyı gösterir.

::: figure fig:plf-parenthesis-count {fig=f2-plf-parenthesis-count width=0.95}
$((p \wedge q) \to \neg (r \vee p))$ formülü boyunca sol parantez eksi sağ parantez sayısı $c$. Her sembolün üstündeki çizginin yüksekliği, o sembolle biten başlangıç diliminin sayısıdır. Sayı, son sembole kadar 1 ya da daha fazla kalır ve son sembolde 0 olur.
:::

::: lemma lem:plf-parenthesis-count (Parantez sayısı)
$\varphi$ bir formül olsun. O zaman:

1. $c(\varphi) = 0$;
2. $\varphi$'nin boş olmayan her öz başlangıç dilimi $\tau$ için $c(\tau) > 0$ olur ya da $\tau$ yalnızca $\neg$ sembolünden oluşur.
:::

::: proof
İki iddiayı da bütün formüller için, $\varphi$'nin uzunluğu üzerinde güçlü tümevarımla ispatlarız (@thm:strong-induction). $\varphi$ bir formül olsun ve iki iddianın daha kısa bütün formüller için doğru olduğunu varsayalım. 2. iddianın iki durumunda da $c(\tau) \geq 0$ olduğuna dikkat edin. @lem:plf-forms gereğince üç durum vardır.

$\varphi$ bir değişken ya da $\bot$ ise $c(\varphi) = 0$ olur ve $\varphi$'nin uzunluğu 1'dir, bu yüzden boş olmayan bir öz başlangıç dilimi yoktur.

$\varphi = \neg \psi$ ise $c(\varphi) = c(\psi) = 0$ olur. $\varphi$'nin boş olmayan bir öz başlangıç dilimi ya $\neg$ ya da $\neg \tau$ olur; burada $\tau$, $\psi$'nin boş olmayan bir öz başlangıç dilimidir. İkinci durumda, $\psi$ için tümevarım hipotezi gereğince ya $c(\tau) > 0$ olur ya da $\tau$ yalnızca $\neg$'den oluşur; dolayısıyla aynısı $\neg \tau$ için de geçerlidir.

$\varphi = (\psi \circ \chi)$ ise $c(\varphi) = 1 + c(\psi) + c(\chi) - 1 = 0$ olur. $\varphi$'nin boş olmayan bir öz başlangıç dilimi şunlardan biridir:
$$ (, \quad (\tau, \quad (\psi, \quad (\psi \circ, \quad (\psi \circ \tau', \quad (\psi \circ \chi , $$
Burada $\tau$ ve $\tau'$, sırasıyla $\psi$ ve $\chi$'nin boş olmayan öz başlangıç dilimleridir. Sayıları $1$, $1 + c(\tau)$, $1$, $1$, $1 + c(\tau')$ ve $1$'dir. $c(\tau) \geq 0$ ve $c(\tau') \geq 0$ olduğundan bunların her biri en az 1'dir.
:::

::: corollary cor:plf-no-prefix (Hiçbir formül başka bir formülle başlamaz)
Bir formülün hiçbir öz başlangıç dilimi formül değildir.
:::

::: proof
Boş dizgi bir formül değildir, çünkü bir kuruluş dizisinde boş dizgi yoktur. Yalnızca $\neg$'den oluşan bir dizgi de formül değildir. @lem:plf-forms gereğince bu dizgi, aynı türden daha kısa bir $\psi$ formülüyle $\neg \psi$ olurdu ve uzunluk üzerinde tümevarımla bu, boş dizgide biter. Şimdi $\tau$, bir formülün boş olmayan bir öz başlangıç dilimi olsun. @lem:plf-parenthesis-count gereğince $c(\tau) > 0$ olur ya da $\tau$ yalnızca $\neg$'den oluşur. İlk durumda $\tau$ formül değildir, çünkü her formülün sayısı 0'dır. İkinci durumda da formül değildir.
:::

::: lean cor:plf-no-prefix
:::

## Tek türlü okunabilirlik

::: theorem thm:plf-unique-readability (Tek türlü okunabilirlik)
Her $\varphi$ formülü, @lem:plf-forms lemmasındaki dört biçimden tek birindedir. Ayrıca:

1. $\varphi = \neg \psi$ ise $\psi$ formülü tektir;
2. $\varphi = (\psi \circ \chi)$ ise $\psi$ ve $\chi$ formülleri ile $\circ$ ikili bağlacı tektir.
:::

::: proof
$\varphi$'nin ilk sembolü biçimi belirler. $\neg \psi$ biçimindeki bir formül $\neg$ ile başlar. $(\psi \circ \chi)$ biçimindekiler sol parantezle başlar. Atomik bir formül ise bir değişken ya da $\bot$'dur. Bu yüzden hiçbir formülün iki biçimi yoktur.

$\varphi = \neg \psi$ ise $\psi$, $\varphi$'nin ilk sembolü atılmış hâlidir, dolayısıyla tektir.

$\varphi = (\psi \circ \chi) = (\psi' \circ' \chi')$ olsun; burada $\psi, \chi, \psi', \chi'$ formüller, $\circ, \circ'$ ikili bağlaçlardır. İlk sembolü atın. O zaman $\psi$ ve $\psi'$ formüllerinin ikisi de $\varphi$'nin ikinci sembolünde başlar, bu yüzden biri ötekinin başlangıç dilimidir. @cor:plf-no-prefix gereğince hiçbiri ötekinin öz başlangıç dilimi olamaz, yani $\psi = \psi'$ olur. Sonraki sembol $\circ = \circ'$ verir. Geriye $\chi)$ ve $\chi')$ kalır, dolayısıyla $\chi = \chi'$ olur.
:::

::: lean thm:plf-unique-readability
:::

Atomik olmayan bir formülün biçimi onun *ana bağlacını* verir: $\neg \psi$ için $\neg$, $(\psi \circ \chi)$ için $\circ$. Teorem, ana bağlacın ve parçaların iyi tanımlı olduğunu söyler.

::: corollary cor:plf-unique-tree (Her formül için bir ağaç)
Her formül, tek bir oluşum ağacının dizgisidir.
:::

::: proof
$\varphi$'nin uzunluğu üzerinde güçlü tümevarımla. $\varphi$ atomik ise ağaç, etiketi $\varphi$ olan tek bir yapraktır. $\varphi = \neg \psi$ ise $\varphi$ için herhangi bir ağacın kökünün etiketi $\neg$'dir ve alt ağacı $\psi$ için bir ağaçtır. @thm:plf-unique-readability gereğince $\psi$ tektir ve tümevarım hipotezi gereğince $\psi$'nin tek bir ağacı vardır. $(\psi \circ \chi)$ durumu, iki alt ağaçla aynı biçimde gider.
:::

::: lean cor:plf-unique-tree
:::

Bu yüzden bir formülün o tek oluşum ağacından söz edebiliriz. Bundan sonra bir formülle ağacı arasında ayrıca belirtmeden geçeceğiz. Formüller için **tek türlü okunabilirlik** (unique readability) özelliği bu anlamda geçerlidir: her formülün tek bir ağacı vardır.

## Bir formülü bir programla okumak

@thm:plf-unique-readability ispatı aynı zamanda bir algoritmadır. Formülü soldan sağa okur ve ne yapılacağını her zaman sıradaki sembol belirler.

::: algorithm alg:plf-parse (Bir formülü okumak)
1. sıradaki sembolden başlayan bir formülü şöyle okuyun
2. | sembol bir değişken ya da $\bot$ ise: o etiketli bir yaprak döndürün
3. | sembol $\neg$ ise: bir $\psi$ formülü okuyun ve $\psi$'nin üstünde $\neg$ bulunan ağacı döndürün
4. | sembol $($ ise: bir $\psi$ formülü, bir $\circ$ ikili bağlacı, bir $\chi$ formülü ve $)$ sembolünü okuyun; $\psi$ ve $\chi$'nin üstünde $\circ$ bulunan ağacı döndürün
5. | aksi hâlde: durun ve dizginin formül olmadığını bildirin
6. en dıştaki okumadan sonra hiçbir sembolün kalmadığını kontrol edin
:::

Dizgi bir formül olduğunda algoritma onun ağacını döndürür. Her özyinelemeli okuma, verilen yerde başlayan bir formül döndürür ve @cor:plf-no-prefix orada başlayan daha kısa ya da daha uzun başka bir formül olmadığını söyler. Bu yüzden hiçbir seçim yanlış olmaz. Her sembol bir kez okunur, dolayısıyla süre dizginin uzunluğuyla doğrusal artar. Ne yapılacağına sıradaki sembole bakarak karar veren, dilbilgisinin her parçası için bir özyinelemeli çağrı kullanan yönteme özyinelemeli iniş denir.

examples/F2/formula programı @alg:plf-parse algoritmasını izler. Aşağıda, bir formülü okuyan `formula` yönteminin gövdesi var; `p.next()` sıradaki sembolü verir.

```go file=examples/F2/formula/formula.go region=parse
t, ok := p.next()
if !ok {
    return nil, fmt.Errorf("formula: the string ends inside a formula")
}
switch {
case isVar(t):
    return V(t), nil
case t == "⊥":
    return Falsum(), nil
case t == "¬":
    a, err := p.formula()
    if err != nil {
        return nil, err
    }
    return Neg(a), nil
case t == "(":
    a, err := p.formula()
    if err != nil {
        return nil, err
    }
    c, _ := p.next()
    k, ok := binary[c]
    if !ok {
        return nil, fmt.Errorf("formula: a binary connective is missing at symbol %d", p.pos)
    }
    b, err := p.formula()
    if err != nil {
        return nil, err
    }
    if r, _ := p.next(); r != ")" {
        return nil, fmt.Errorf("formula: ) is missing at symbol %d", p.pos)
    }
    return Binary(k, a, b), nil
}
return nil, fmt.Errorf("formula: no formula starts with %q", t)
```

Paket bir ağacı dizgi olarak da yazdırır ve testleri, büyük bir test kümesindeki her formül için okuyup yazdırmanın girdiyi geri verdiğini kontrol eder.

## Polonya gösterimi

Parantezler, tek türlü okunabilirliği sağlamanın bir yoludur. Jan Łukasiewicz başka bir yol buldu: bağlacı parçalarından önce yazın ve parantezleri bırakın. Bir formülün *Polonya biçimi* ağacından tanımlanır. Atomik bir formülün Polonya biçimi kendisidir. $\neg \psi$ formülünün Polonya biçimi $\neg$ ve onu izleyen $\psi$'nin Polonya biçimidir. $(\psi \circ \chi)$ formülünün Polonya biçimi ise $\circ$ ve onu izleyen $\psi$ ile $\chi$'nin Polonya biçimleridir. Bu biçim, ağacın etiketlerini önce kök, sonra sol alt ağaç, sonra sağ alt ağaç sırasıyla, yani önsıra ile listeler.

::: example ex:plf-polish (Polonya biçimi)
$((p \to q) \to (\neg p \vee r))$ formülünün Polonya biçimi $\to \to p q \vee \neg p r$ olur. @fig:plf-polish içindeki resim, her düğümü önsıraya göre numaralanmış ağacı gösterir. Polonya biçimi, etiketleri bu sırayla listeler. $p \wedge q \vee r$ ifadesinin iki okunuşunun Polonya biçimleri $\vee \wedge p q r$ ve $\wedge p \vee q r$ olur; bunlar iki farklı dizgidir.
:::

::: figure fig:plf-polish {fig=f2-plf-polish width=0.95}
$((p \to q) \to (\neg p \vee r))$ formülünün ağacı ve önsıraya göre numaralanmış düğümleri. $\to \to p q \vee \neg p r$ Polonya biçimi etiketleri bu sırayla listeler ve parantez gerektirmez.
:::

Polonya gösterimi de tek türlü okunabilirdir (@exr:plf-polish). Polonya biçimindeki bir dizgiyi okumak için her değişkene ve $\bot$'a $1$, $\neg$'ye $0$, her ikili bağlaca $-1$ ağırlığını verin. Bir dizgi, ancak ve ancak toplam ağırlığı 1 ise ve boş olmayan her öz başlangıç diliminin ağırlığı en çok 0 ise bir formülün Polonya biçimidir. Go paketi Polonya biçimindeki dizgileri aynı özyinelemeli inişle okur; 4. adımda kontrol edilecek parantez yoktur.

::: check chk:plf-unique-readability
1. $(\neg (p \vee q) \leftrightarrow (\neg p \wedge \neg q))$ formülünün oluşum ağacını çizin ve ana bağlacını söyleyin.
2. $(\neg (p \to q) \vee p)$ formülünün her başlangıç dilimi $\tau$ için $c(\tau)$ değerini hesaplayın.
3. $((p \wedge q) \to \neg r)$ formülünü Polonya biçiminde yazın ve $\leftrightarrow \neg p \vee q \neg r$ dizgisini olağan biçime geri okuyun.
:::
