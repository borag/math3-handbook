---
title: Halkalar
source: content/A4-rings/01-rings-ideals/01-rng-rings.md
source_hash: "7d0e00e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tam sayıların iki işlemi vardır. Toplama, A3'te gösterildiği gibi onları bir değişmeli grup yapar. Çarpma ise $a(b + c) = ab + ac$ dağılma özelliği ile toplamaya bağlanır. Halka, bu biçimde davranan iki işlemi olan her kümedir.

## Aksiyomlar

::: definition def:rng-ring (Halka)
Bir $R$ kümesi üzerinde bir toplama $(a, b) \mapsto a + b$ ve bir çarpma $(a, b) \mapsto ab$ olmak üzere iki ikili işlem varsa ve şunlar sağlanıyorsa $R$'ye **halka** (ring) denir:

1. $(R, +)$ bir değişmeli gruptur; birim elemanı $0$'dır ve $a$'nın tersi $-a$'dır;
2. çarpma birleşmelidir: her $a, b, c$ için $(ab)c = a(bc)$;
3. öyle bir $1$ elemanı vardır ki her $a$ için $1a = a1 = a$ olur;
4. dağılma özellikleri sağlanır: her $a, b, c$ için $a(b + c) = ab + ac$ ve $(a + b)c = ac + bc$.
:::

::: lean def:rng-ring
:::

İlk aksiyom, A3'teki [[abelian-group|değişmeli grup]] tanımıdır (@def:grp-abelian) ve $R$'nin toplamsal grubu bu gruptur. Çarpma $R$'yi bir grup yapmaz, çünkü $0$'ın tersi yoktur (aşağıdaki küçük halka dışında). İki dağılma özelliği, iki işlemi birbirine bağlayan tek aksiyomlardır. Bunlar olmasa halka, aynı küme üzerinde birbiriyle ilgisiz iki yapıdan ibaret olurdu.

$1$ elemanı tektir: $1'$ ikinci bir eleman ise $1 = 1 \cdot 1' = 1'$ olur. Ona $R$'nin birim elemanı diyoruz. Bazı kitaplar birim eleman istemez ve onlara göre çift tam sayılar $2\mathbb{Z}$ bir halkadır. Bu ciltte her halkanın bir $1$'i vardır, bu yüzden $2\mathbb{Z}$ halka değildir.

::: definition def:rng-commutative (Değişmeli halka)
$R$ halkasında her $a, b$ için $ab = ba$ ise $R$'ye **değişmeli halka** (commutative ring) denir.
:::

::: lean def:rng-commutative
:::

::: example ex:rng-number-rings (Sayı halkaları)
1. Tam sayılar $\mathbb{Z}$, rasyonel sayılar $\mathbb{Q}$, gerçek sayılar $\mathbb{R}$ ve karmaşık sayılar $\mathbb{C}$, her zamanki işlemlerle değişmeli halkalardır. Aksiyomlar aritmetiğin kurallarıdır.
2. A1'deki her [[field|cisim]] (@def:field) değişmeli bir halkadır. Cisim daha fazlasını ister: sıfırdan farklı her elemanın tersi vardır.
3. $n \geq 1$ için $\mathbb{Z}/n$ halkası, $n$ modülünde [[residue-class|kalan sınıfları]]nın $\{0, 1, \dots, n - 1\}$ kümesidir; toplama ve çarpma $n$ modülünde yapılır. Bu işlemlerin iyi tanımlı olduğunu eşlik eden ispat cildindeki @prop:pc-congruence-arithmetic gösterir. Aksiyomlar $\mathbb{Z}$'de sağlandığı için $\mathbb{Z}/n$'de de sağlanır.
:::

@fig:rng-two-tables içindeki resim, $\mathbb{Z}/6$'nın iki tablosunu verir. Toplama tablosu devirli bir grubun tablosudur: her satır, üstündeki satırın bir yer kaydırılmış hâlidir. Çarpma tablosunda böyle bir düzen yoktur. $0$ satırı tamamen $0$'dır, $1$ satırı başlıkları kopyalar, $2$, $3$ ve $4$ satırları bazı değerleri tekrarlar, bazılarını da içermez.

::: figure fig:rng-two-tables {fig=a4-rng-two-tables width=0.95}
$\mathbb{Z}/6$'nın iki tablosu; $0$ içeren hücreler koyu. Solda: her satırında her elemanın bir kez bulunduğu toplama tablosu. Sağda: $1$ içeren hücrelerin daire içine alındığı çarpma tablosu. $1$ ve $5$ satırları her elemanı bir kez içerir. $2$, $3$ ve $4$ satırları ilk sütundan başka yerlerde de $0$ içerir ve bazı elemanları içermez.
:::

## Sıfır halkası

$0 + 0 = 0$ ve $0 \cdot 0 = 0$ ile $\{0\}$ kümesi bir halkadır. Birim elemanı $0$'dır, yani bu halkada $1 = 0$ olur. Buna sıfır halkası denir; bu halka $\mathbb{Z}/1$ halkasıdır. @prop:rng-basic-rules içindeki 5. maddenin gösterdiği gibi, $1 = 0$ olan tek halka budur. Bu ciltteki teoremlerin çoğu onu “$1 \neq 0$ olan bir halka” sözleriyle dışarıda bırakır.

## Aksiyomlardan çıkan kurallar

Sayılar için kullandığımız işaret kuralları aksiyomlardan çıkar. Bu yüzden bir sonraki kısımdaki matris ve fonksiyon halkaları dâhil her halkada geçerlidir.

::: proposition prop:rng-basic-rules (İşaret kuralları)
$R$ bir halka ve $a, b, c \in R$ olsun. O zaman:

1. $0a = a0 = 0$;
2. $(-a)b = a(-b) = -(ab)$;
3. $(-a)(-b) = ab$;
4. $(-1)a = -a$;
5. $1 = 0$ ise $R = \{0\}$;
6. $a(b - c) = ab - ac$ ve $(a - b)c = ac - bc$.
:::

::: proof
1. Dağılma özelliğine göre $0a = (0 + 0)a = 0a + 0a$. İki tarafa $-(0a)$ ekleyin: $0 = 0a$ bulunur. $a0 = 0$ ispatı, öbür dağılma özelliğiyle aynıdır.
2. 1\. maddeye göre $ab + (-a)b = (a + (-a))b = 0b = 0$. Demek ki $(-a)b$, $ab$'nin toplamsal tersidir ve bu ters $(R, +)$ grubunda tektir. Böylece $(-a)b = -(ab)$. Aynı biçimde $a(-b) = -(ab)$.
3. 2\. maddeyi iki kez kullanırsak $(-a)(-b) = -(a(-b)) = -(-(ab)) = ab$.
4. 2\. maddeye göre $(-1)a = -(1a) = -a$.
5. $1 = 0$ ise 1. maddeye göre her $a$ için $a = 1a = 0a = 0$.
6. Dağılma özelliği ve 2. maddeye göre $a(b - c) = ab + a(-c) = ab - ac$. İkinci kural benzerdir.
:::

::: lean prop:rng-basic-rules
:::

İspatın 1. maddesi, $1 \neq 0$ olan bir halkada $0$'ın neden tersi olmadığını gösterir: $0b = 1$ ise $1 = 0$ olur. Bu yüzden sıfır halkası dışındaki her halkada “sıfıra bölme” imkânsızdır.

Katlar ve kuvvetler A3'teki gibi tanımlanır. $k \geq 1$ tam sayısı için $ka$, $k$ terimli $a + a + \dots + a$ toplamıdır, $0a$ ise $0$'dır ve $(-k)a$ da $-(ka)$'dır. Bunlar $(R, +)$ grubunda $a$'nın katlarıdır. $a^k$ kuvveti, $a$'nın $k$ kopyasının çarpımıdır ve $a^0 = 1$'dir. $a^j a^k = a^{j+k}$ ve $(a^j)^k = a^{jk}$ kuralları birleşme özelliğinden, $(ka)b = k(ab) = a(kb)$ kuralı ise dağılma özelliklerinden gelir.

::: example ex:rng-binomial (Toplamın karesi)
Her halkada $(a + b)^2 = (a + b)a + (a + b)b = a^2 + ba + ab + b^2$ olur. $ab = ba$ olduğunda bu, $a^2 + 2ab + b^2$'dir. Değişmeli bir halkada binom teoremi her zamanki ispatla geçerlidir, çünkü bu ispat yalnızca dağılma özelliklerini ve $ab = ba$ eşitliğini kullanır. Değişmeli olmayan bir halkada $ab + ba$ terimi $2ab$ olmak zorunda değildir. @exr:rng-square-of-sum alıştırmasında $(A + B)^2 \neq A^2 + 2AB + B^2$ olan iki matris bulunur.
:::

::: pitfall pit:rng-cancel (Sadeleştirme her zaman yapılamaz)
$a \neq 0$ iken $ab = ac$ eşitliğinden $b = c$ sonucunu çıkaramayız. $\mathbb{Z}/6$ içinde $3 \cdot 1 = 3 \cdot 5 = 3$ olur ama $1 \neq 5$. $ab = ac \Rightarrow b = c$ kuralı için $a$'nın bir tersi ya da en azından $a$'nın bir sıfır bölen olmaması gerekir. Bu iki koşul @sec:rng-units kısmında incelenir.
:::

::: check chk:rng-rings
1. Tek sayılar kümesi, her zamanki işlemlerle bir halka mıdır? Tam sayılar kümesi, her zamanki toplama ve $a * b = 0$ çarpımıyla bir halka mıdır?
2. Değişmeli bir halkada $(a - b)(a + b) = a^2 - b^2$ olduğunu ispatlayın. Hangi adım $ab = ba$ eşitliğini kullanıyor?
3. $\mathbb{Z}/6$ içinde $(-2)(-3)$ değerini iki yolla bulun: @prop:rng-basic-rules içindeki 3. maddeyle ve önce $-2$ ile $-3$'ü hesaplayarak.
:::
