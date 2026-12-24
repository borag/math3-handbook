---
title: CAT(0) uzayları
source: content/G17-geometric-group-theory/09-cat-zero-spaces/02-catz-definition.md
source_hash: "16e8a5b3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:catz-space (CAT(0) uzayı)
Bir $X$ jeodezik uzayındaki bir üçgenin kenarları üzerindeki bütün $u, v$ noktaları ve bunların $\bar u, \bar v$ karşılaştırma noktaları için $d(u, v) \leq |\bar u - \bar v|$ ise bu üçgen incedir. Her üçgeni ince olan bir jeodezik uzaya **CAT(0) uzayı** (CAT(0) space) denir.
:::

Bu ad Gromov'a aittir. Harfler Cartan, Alexandrov ve Toponogov'un yerine geçer, $0$ ise düzlemin eğriliğidir. Buradaki “ince” (thin), @def:hypg-slim ile tanımlanan “ince” (slim) ile aynı şey değildir: bir $\delta$ sabiti yoktur ve her büyüklükte düz üçgene izin verilir. Tanımı test etmek için bir köşe ve bir orta nokta yeter (@fig:catz-cn).

::: figure fig:catz-cn {fig=g17-catz-cn width=0.95}
$\mathbb{H}^2$'nin disk modelinde bir üçgen ve onun karşılaştırma üçgeni. Soldaki $[p, m]$ kenarortayı sağdakinden daha kısadır. CN eşitsizliği bu kenarortayın karesini kenarların kareleriyle karşılaştırır.
:::

::: proposition prop:catz-cn (CN eşitsizliği)
Bir $X$ jeodezik uzayı için şu önermeler denktir.

1. $X$ bir CAT(0) uzayıdır.
2. Her $p \in X$ ve her $c \colon [0, L] \to X$ jeodeziği için $s \mapsto d(p, c(s))^2 - s^2$ fonksiyonu dışbükeydir.
3. Bütün $p, x, y \in X$ için ve bir $[x, y]$ jeodeziğinin her $m$ orta noktası için şu geçerlidir:
$$ d(p, m)^2 \leq \tfrac12 d(p, x)^2 + \tfrac12 d(p, y)^2 - \tfrac14 d(x, y)^2 . $$ {#eq:catz-cn}
:::

::: proof
$s = (1 - t)a + tb$ için $s^2 = (1 - t)a^2 + tb^2 - t(1 - t)(a - b)^2$ olur. Demek ki önerme 2, bir $[x, y]$ jeodeziğinin $t$ oranındaki her $z$ noktası için şunu söyler:
$$ d(p, z)^2 \leq (1 - t)\, d(p, x)^2 + t\, d(p, y)^2 - t(1 - t)\, d(x, y)^2 . $$ {#eq:catz-fraction}
@eq:catz-stewart gereğince sağ taraf $|\bar p - \bar z|^2$'dir. Böylece 1, 2'yi gerektirir ve 2, $t = \frac12$ alınarak 3'ü gerektirir.

*3, 2'yi gerektirir.* 3 gereğince $f(s) = d(p, c(s))^2 - s^2$ fonksiyonu $f(\frac{a+b}{2}) \leq \frac12 f(a) + \frac12 f(b)$ eşitsizliğini sağlar. $k$ üzerinde tümevarımla, $[0, 1]$ içindeki bütün $t = \frac{j}{2^k}$ kesirleri için $f((1 - t)a + tb) \leq (1 - t)f(a) + tf(b)$ elde ederiz. $f$ sürekli olduğundan bu, bütün $t \in [0, 1]$ için geçerlidir.

*2, 1'i gerektirir.* $u$ ve $v$, bir $p, x, y$ üçgeninin kenarları üzerinde noktalar olsun. İkisi de aynı kenar üzerindeyse $d(u, v) = |\bar u - \bar v|$ olur. Bu yüzden $u \in [p, x]$ ve $v \in [p, y]$ olsun, $u$ da $t$ oranında bulunsun. Önce, $x$ köşesi ve $[p, y]$ kenarı için @eq:catz-fraction gereğince $d(x, v) \leq |\bar x - \bar v|$ olur. Sonra, $v$ noktası ve $[p, x]$ jeodeziği için @eq:catz-fraction şunu verir:
$$ d(u, v)^2 \leq (1 - t)\, d(v, p)^2 + t\, d(v, x)^2 - t(1 - t)\, d(p, x)^2 . $$
$d(v, x)$ yerine $|\bar v - \bar x|$ yazarsak sağ taraf küçülmez ve @eq:catz-stewart gereğince $|\bar u - \bar v|^2$ hâline gelir.
:::

@eq:catz-cn eşitsizliği, Bruhat ve Tits'in **CN eşitsizliği**dir (CN inequality). Düzlemde bu bir eşitliktir. Bütün $x, y$ için, eşitsizliği bütün $p$ için sağlayan bir $m$ orta noktası bulmak yeter: $m'$ başka bir orta nokta ise $p = m'$ almak $d(m', m)^2 \leq 0$ verir, dolayısıyla $m' = m$ olur.

Aşağıdaki sonuç sık sık karşımıza çıkar. $p, q, r, s \in X$ olsun ve $m$, $[p, r]$'nin orta noktası olsun. O zaman $d(q, s)^2 \leq (d(q, m) + d(m, s))^2 \leq 2d(q, m)^2 + 2d(m, s)^2$ olur ve $q$ ile $s$ için CN eşitsizliği şunu verir:
$$ d(p, r)^2 + d(q, s)^2 \leq d(p, q)^2 + d(q, r)^2 + d(r, s)^2 + d(s, p)^2 . $$ {#eq:catz-four-points}
Düzlemdeki bir paralelkenar için eşitlik vardır.

::: proposition prop:catz-geodesics (CAT(0) uzaylarında jeodezikler)
$X$ bir CAT(0) uzayı olsun.

1. Herhangi iki $x, y$ noktasını yalnız bir $[x, y]$ jeodeziği birleştirir.
2. $z$ ve $z'$, sırasıyla $[x, y]$ ve $[x', y']$ üzerinde $t$ oranındaki noktalar olsun. O zaman şu geçerlidir:
$$ d(z, z') \leq (1 - t)\, d(x, x') + t\, d(y, y') . $$ {#eq:catz-convex}
3. Dolayısıyla $z$; $x$, $y$ ve $t$'ye sürekli olarak bağlıdır, yuvarlar dışbükeydir ve $X$ büzülebilirdir.
4. $I$ bir aralık ve $c \colon I \to X$ bir yerel jeodezik olsun: her $s \in I$'nın $I$ içinde, üzerinde $c$'nin uzaklıkları koruduğu bir komşuluğu vardır. O zaman $c$ bütün uzaklıkları korur.
:::

::: proof
1. $c$ ve $c'$, $x$'ten $y$'ye jeodezikler olsun. Köşesi $p = c'(s)$ ve kenarı $c$ olan üçgenin karşılaştırma üçgeni bir doğru parçasıdır. Orada $p$ ve $c(s)$ aynı karşılaştırma noktasına sahiptir, dolayısıyla $c'(s) = c(s)$ olur.
2. $x = x'$ için iki nokta, $x, y, y'$ üçgeninin iki kenarı üzerindedir. Karşılaştırma noktalarının uzaklığı $t\,d(y, y')$'dür. Genel durum bir köşegenle elde edilir (@exr:catz-convex-distance).
3. İlk iddia @eq:catz-convex eşitsizliğinden çıkar. $x' = y' = p$ için eşitsizlik $d(z, p) \leq \max(d(x, p), d(y, p))$ verir, dolayısıyla $B(p, r)$ dışbükeydir. Bir $o \in X$ noktasını sabit tutalım ve $(x, t)$'yi $[o, x]$'in $t$ oranındaki noktasına gönderelim. Bu, sabit bir dönüşümden özdeşliğe bir homotopidir.
4. $I = [0, L]$ olsun, bu yeterlidir. $b$, $c$'nin $[0, b]$ üzerinde uzaklıkları koruduğu en büyük sayı olsun. $b < L$ olduğunu varsayalım. $b > 0$'dır ve $\epsilon < b$ ile $b + \epsilon \leq L$ koşullarını sağlayan bir $\epsilon > 0$ için $c$, $[b - \epsilon, b + \epsilon]$ üzerinde uzaklıkları korur. @prop:catz-cn gereğince $f(s) = d(c(0), c(s))^2 - s^2$ fonksiyonu bu aralıkta dışbükeydir. $s \leq b$ için $0$'dır, dolayısıyla $s > b$ için $f(s) \geq 0$ olur. Buradan $d(c(0), c(b + \epsilon)) \geq b + \epsilon$ çıkar. $0 \leq s \leq s' \leq b + \epsilon$ için $c$'nin üç parçasının uçları arasındaki uzaklıklar sırasıyla en çok $s$, $s' - s$ ve $b + \epsilon - s'$ olur, çünkü $c$ bir yerel jeodeziktir. Bunların toplamı en az $b + \epsilon$'dur, dolayısıyla üçü de eşitliktir ve $d(c(s), c(s')) = s' - s$ olur. Bu, $b$'nin seçimiyle çelişir.
:::

Bütün $x, y \in C$ için $[x, y] \subseteq C$ ise bir $C \subseteq X$ kümesi dışbükeydir. Madde 2 gereğince, parametre aralığı aynı olan herhangi iki jeodezik için $s \mapsto d(c(s), c'(s))$ fonksiyonu dışbükeydir.

::: proposition prop:catz-examples (Örnekler)
Şu uzaylar CAT(0)'dır.

1. İç çarpımlı bir gerçek vektör uzayı, dolayısıyla $E^n$ ve her gerçek Hilbert uzayı.
2. Ayrıtlarının uzunluğu $1$ olan bir ağaç, bir köşede sonsuz sayıda ayrıt buluşsa da.
3. $\mathbb{H}^2$ hiperbolik düzlemi.
4. İki CAT(0) uzayının, $d((x, y), (x', y'))^2 = d(x, x')^2 + d(y, y')^2$ uzaklığıyla $X \times Y$ çarpımı.
:::

::: proof
1. Doğru parçaları jeodeziktir ve @eq:catz-stewart her iç çarpım uzayında aynı ispatla geçerlidir. Bunun $t = \frac12$ durumu, $m = \frac{x + y}{2}$ orta noktası için eşitlik hâlindeki @eq:catz-cn olur.
2. İki $x, y$ noktasını geri dönüşü olmayan tek bir yol birleştirir ve bu yol jeodeziktir. $o$, $p$'den $x$'e ve $p$'den $y$'ye giden yolların son ortak noktası olsun. $a = d(p, o)$, $b = d(x, o)$ ve $c = d(y, o)$ diyelim, $b \geq c$ olsun. $[x, y]$'nin $m$ orta noktası $[x, o]$ üzerinde, $o$'dan $\frac{b - c}{2}$ uzaklığındadır. Dolayısıyla $d(p, m) = a + \frac{b - c}{2}$ olur ve şu geçerlidir:
$$ \tfrac12(a + b)^2 + \tfrac12(a + c)^2 - \tfrac14(b + c)^2 - \bigl( a + \tfrac{b - c}{2} \bigr)^2 = 2ac \geq 0 . $$
3. $\mathbb{H}^2$'deki bir üçgenin kenarları $a, b, c$, $c$'nin karşısındaki açısı da $\gamma$ olsun. $c^2 \geq a^2 + b^2 - 2ab\cos\gamma$ olduğunu iddia ediyoruz. $\varphi(w) = \cosh\sqrt w = \sum_{k \geq 0} \frac{w^k}{(2k)!}$ fonksiyonu $w \geq 0$ için artan ve dışbükeydir. Dolayısıyla $h(s) = \varphi(a^2 + b^2 - 2abs)$, $s \in [-1, 1]$ için dışbükeydir ve uçlardaki değerleri $h(\pm 1) = \cosh(a \mp b) = \cosh a \cosh b \mp \sinh a \sinh b$ olur. Dışbükey bir fonksiyon kirişinin altında kalır. $s = \cos\gamma$ ve @eq:qiso-cosine ile şunu elde ederiz:
$$ \varphi(a^2 + b^2 - 2ab\cos\gamma) \leq \cosh a \cosh b - \cos\gamma \sinh a \sinh b = \cosh c = \varphi(c^2) , $$
$\varphi$ artan olduğundan iddia buradan çıkar. Şimdi $m$, $[x, y]$'nin orta noktası, $\gamma$ da $[m, p]$ ile $[m, x]$ arasındaki açı olsun. $[m, p]$ ile $[m, y]$ arasındaki açı $\pi - \gamma$'dır. $p, m, x$ ve $p, m, y$ üçgenleri için iki iddiayı toplarız. $\cos\gamma$ içeren terimler sadeleşir ve @eq:catz-cn eşitsizliğini elde ederiz.
4. Uzunlukları $a$ ve $b$ olan iki jeodezik, $L = \sqrt{a^2 + b^2} > 0$ olmak üzere $\frac{a}{L}$ ve $\frac{b}{L}$ sabit hızlarıyla katedildiğinde $X \times Y$'nin bir jeodeziğini oluşturur. Dolayısıyla $[x, x']$'nün $m$ orta noktası ve $[y, y']$'nün $n$ orta noktası bir $(m, n)$ orta noktası verir. $X$ ve $Y$ için CN eşitsizliklerinin toplamı, $(m, n)$ için olan eşitsizliktir.
:::

Demek ki iki ağacın çarpımı ve bir ağaç ile bir doğrunun çarpımı CAT(0)'dır. Bir çember, bir küre ve maksimum normuyla düzlem CAT(0) değildir, çünkü bazı noktaları birden fazla jeodezik birleştirir.

::: check chk:catz-definition
1. Bir ağacın hangi $p, x, y$ noktaları için @eq:catz-cn bir eşitliktir?
2. $x, y$, bir CAT(0) uzayının $d(x, y) = 2$ koşulunu sağlayan noktaları olsun, ayrıca $d(p, x) \leq 1.1$ ve $d(p, y) \leq 1.1$ olsun. $p$, $[x, y]$'nin orta noktasından en çok ne kadar uzakta olabilir?
:::
