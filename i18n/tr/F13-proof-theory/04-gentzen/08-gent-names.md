---
title: Sonlu nesnelerle bir tutarlılık ispatı
source: content/F13-proof-theory/04-gentzen/08-gent-names.md
source_hash: "c3925258"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 4.5'teki ispat $\mathsf{PA}$'nın tutarlı olduğunu gösterir, ama sonsuz ağaçlardan söz eder. Sonlucu bir ispat bunu yapamaz. Yine de bütün sonsuz ağaçlarımız sonlu ispatlardan birkaç işlemle gelir. Demek ki ağacı değil, işlemleri yazabiliriz. Sonlu bir ifade ağacın nasıl yapıldığını söyler ve bir makine, istendiğinde son kuralı ve sonraki sekuentleri bu ifadeden hesaplar. Bu fikir G. Mints'indir, bizim kullandığımız biçimi ise W. Buchholz vermiştir [@mints1978; @buchholz1997].

## Küçük bir ad

Bu kısım boyunca tek bir türetimi, @ex:gent-one-cut içindeki kesmeyi izliyoruz. $C = \forall x \, X(x)$ ve $E = \exists x \, (X(x) \wedge \neg X(S(x)))$ olsun. Türetimde $C$ üzerinde bir kesme vardır. Solda, dişleri $\neg X(0), E, X(n)$ olan tarak vardır, sağda ise $C$ bir kez, 3 sayısı için kullanılır. *Adını* şöyle yazarız:
$$ h \; = \; \mathsf{K}_C \bigl( \mathsf{Comb}(X) , \; \mathsf{Ex}^3 ( \mathsf{Id}(X(3)) ) \bigr) . $$ {#eq:gent-small-name}
$\mathsf{K}_C$, $C$ üzerinde bir kesmeyi temsil eder. $\mathsf{Comb}(X)$ işareti tarağın tamamını temsil eder ve sonsuz sayıda diş için sonlu bir işarettir. $\mathsf{Id}(X(3))$, $X(3), \neg X(3)$ aksiyomudur ve $\mathsf{Ex}^3$, 3 sayısıyla bir $\exists$ adımıdır.

Bir ad hakkında ne sorabiliriz? Son sekuenti, son kuralı, $n$ numaralı öncülü ve ordinali sorarız. $h$ için bütün cevaplar addan okunabilir. Sekuent $\neg X(0), E, X(3)$'tür. Kural bir kesmedir ve iki parça, parantez içindeki adlardır. Ordinal $\omega + 1$'dir. $\mathsf{Comb}(X)$'e 1000 numaralı parçasını sorarsak yüksekliği 2000 olan dişin bir adıyla cevap verir.

Şimdi kesmeyi eleyelim. $h$'nin önüne bir $\mathsf{E}$ işareti koyarız ve hepsi budur. $\mathsf{E} h$ adı, @thm:gent-cut-elimination teoreminin bir adımından sonraki türetimi temsil eder. Peki son kuralı nedir? Teoremin ispatı $h$'nin son kuralına, yani $C$ üzerindeki bir kesmeye bakar. İki öncüldeki kesmeleri eler, sonra indirgeme lemmasını kullanır. Demek ki sonucun adı $\mathsf{R}_C(\mathsf{E} h_0, \mathsf{E} h_1)$'dir; burada $h_0$ ve $h_1$, $h$'nin parçalarıdır ve $\mathsf{R}_C$, lemma için bir işarettir. $\mathsf{E} h$'nin son kuralını bulmak için bu yeni ada bakmamız gerekirdi ve o da bizi başka bir ada gönderebilir. Arama uzun sürebilir.

Küçük bir hile aramayı durdurur. Sonsuz dallı hesapta bir kurala daha, *yineleme kuralına* izin veririz: $\Gamma$'dan $\Gamma$'yı çıkarın. Kural ne sekuenti ne de doğruluğunu değiştirir. Bir makine için bu, “hâlâ çalışıyorum, parçama sor” demenin bir yoludur. $\mathsf{E} h$'nin son kuralı artık bir yinelemedir ve tek parçası $\mathsf{R}_C(\mathsf{E} h_0, \mathsf{E} h_1)$'dir. Bu cevabı hemen verebiliriz. Ordinal her kuralın öncülünde daha küçük olmalıdır ve bunu yineleme için de isteriz. Demek ki bir makine sonsuza kadar çalışıyor olamaz. Tutarlılık ispatı bu olacak.

## Adlar ve parçaları

Bir tümel evetleme olan ya da $\forall$ ile başlayan bir $C$ formülü için $C_k$, $k$ numaralı parçası olsun: $C = C_0 \wedge C_1$ ise $k$, 0 ya da 1'dir; $C = \forall x \, B(x)$ ise $C_k = B(k)$'dir. O zaman $\neg C$ bir tikel evetleme ya da $\exists$ ile başlayan bir formüldür ve parçaları $\neg C_k$'lerdir.

::: definition def:gent-names (Adlar) {lean="none: the program in examples/F13/omegaproofs has the names as a Go type, and there is no version in Lean yet"}
*Ad*, sonlu bir $h$ ifadesidir. Bir $\operatorname{End}(h)$ son sekuenti, bir $o(h)$ kodu ve kesme rankını sınırlayan bir $c(h)$ sayısı vardır. Esas formülü ya da kesme formülüyle birlikte bir $\operatorname{rule}(h)$ son kuralı ve bu kuralın öncülleri için $h[n]$ parçaları vardır. *Temel adlar* şu tablodadır.

| Ad | Son sekuent | $o(h)$ | Son kural ve parçalar |
| --- | --- | --- | --- |
| $\mathsf{F}(d, \sigma)$ | $\Gamma\sigma$ değer biçimi | $d$'nin yüksekliği | @lem:gent-finite içindekiler |
| $\mathsf{T}(A)$ | $A$ | $\operatorname{rk}(A)$ | @thm:gent-omega-complete içindekiler |
| $\mathsf{Id}(A)$ | $A, \neg A$ | $2 \operatorname{rk}(A)$ | @lem:gent-identity içindekiler |
| $\mathsf{Comb}(A)$ | $\neg A(0), E, \forall x \, A(x)$ | $\omega$ | ω-kuralı, @lem:gent-induction içindeki dişler |
| $\mathsf{Ind}(B)$ | $B$ | $\omega + 4 + k$ | @lem:gent-induction içindekiler |

Burada $d$, $\Gamma$'nın Bölüm 2'nin hesabındaki sonlu bir türetimidir ve $\sigma$, ondaki serbest değişkenlere sayılar verir. $\mathsf{T}(A)$'daki $A$, $\mathsf{Q}$'nun bir aksiyomudur ya da böyle bir aksiyomdan parçalara geçilerek ulaşılan doğru bir formüldür. $B$, önünde $k$ niceleyici bulunan bir tümevarım aksiyomudur. $c(\mathsf{F}(d, \sigma))$, $d$'nin kesme rankıdır ve öbür temel adlarda $c(h) = 0$'dır.

$h_0$ ve $h_1$ adsa, bir kuralla atılan bir adım daha için $\mathsf{And}(h_0, h_1)$, $\mathsf{Or}^i(h_0)$, $\mathsf{Ex}^n(h_0)$ ve $\mathsf{K}_C(h_0, h_1)$ adları vardır. Adımın esas formülü ada aittir ve metinden anlaşıldığında onu yazmayız. $\mathsf{K}_C(h_0, h_1)$'in son sekuentinde $\operatorname{End}(h_0)$'ın $C$ dışındaki formülleri ve $\operatorname{End}(h_1)$'in $\neg C$ dışındaki formülleri vardır. Öbür üçü için, parçaların formüllerini yardımcı formüller olmadan alın ve esas formülü ekleyin. Ordinal, parçaların büyük ordinalinin bir fazlasıdır ve $c$, parçaların $c$ sayılarının maksimumudur. $\mathsf{K}_C$ için ayrıca en az $\operatorname{rk}(C) + 1$'dir.

Adlar üzerinde üç *işlem* vardır.

1. *Terslenme* $\mathsf{I}_C^k(h)$; burada $C$ bir tümel evetlemedir ya da $\forall$ ile başlar. Son sekuentte $C_k$ ve $\operatorname{End}(h)$'nin $C$ dışındaki bütün formülleri vardır; $o$ ve $c$, $h$'ninkilerdir. $\operatorname{rule}(h)$'nin esas formülü $C$ ise son kural, parçası $\mathsf{I}_C^k(h[k])$ olan bir yinelemedir. Öbür bütün durumlarda son kural $\operatorname{rule}(h)$'dir ve parçaları $\mathsf{I}_C^k(h[n])$'lerdir.
2. *İndirgeme* $\mathsf{R}_C(h_0, h_1)$; burada $C$ bir tümel evetleme, $\forall$ ile başlayan bir formül, bir $X(m)$ literali ya da $X$'siz bir doğru literaldir. Son sekuentinde $\operatorname{End}(h_0)$'ın $C$ dışındaki formülleri ve $\operatorname{End}(h_1)$'in $\neg C$ dışındaki formülleri vardır. Şöyle tanımlarız:
$$ o = o(h_0) \oplus o(h_1) , \qquad c = \max \bigl( c(h_0), c(h_1), \operatorname{rk}(C) \bigr) . $$
Son kural, şu durumlardan uygun olan ilkinden gelir.

   (a) Son sekuent bir aksiyomsa kural bu aksiyomdur.

   (b) $\operatorname{rule}(h_1)$'in esas formülü $\neg C$, yardımcı formülü $\neg C_k$ ise kural, $C_k$ üzerinde, parçaları $\mathsf{I}_C^k(h_0)$ ve $\mathsf{R}_C(h_0, h_1[0])$ olan bir kesmedir.

   (c) $\operatorname{rule}(h_1)$ bir aksiyomsa kural ve parçalar $h_0$'ınkilerdir.

   (d) Değilse kural $\operatorname{rule}(h_1)$'dir ve parçaları $\mathsf{R}_C(h_0, h_1[n])$'lerdir.
3. *Eleme* $\mathsf{E} h$. Son sekuent $\operatorname{End}(h)$'dir, $o(\mathsf{E} h) = \omega^{o(h)}$ ve $c(\mathsf{E} h)$, $c(h) - 1$'dir ya da $c(h) = 0$ ise 0'dır. $\operatorname{rule}(h)$, $C$ üzerinde bir kesmeyse son kural, parçası $\mathsf{R}_C(\mathsf{E} h[0], \mathsf{E} h[1])$ olan bir yinelemedir. Öbür bütün durumlarda son kural $\operatorname{rule}(h)$'dir ve parçaları $\mathsf{E} h[n]$'lerdir.

$C$, 2'deki biçimlerden hiçbirinde değilse $\neg C$ bunlardan birindedir ve $\mathsf{R}_C(h_0, h_1)$, $\mathsf{R}_{\neg C}(h_1, h_0)$'ı temsil eder.
:::

Üç işlem, @lem:gent-inversion, @lem:gent-reduction ve @thm:gent-cut-elimination ispatlarının program olarak okunmuş hâlidir. (a)-(d) durumları, indirgeme lemmasının durumlarıdır. (c) durumunda $\operatorname{End}(h_1)$ aksiyomu kendi $\neg C$ formülüne ihtiyaç duyar, dolayısıyla $C$ bir $X(m)$ literalidir ve sonuç için $h_0$ yeterlidir.

Kısım 4.5'te bir eleme $\alpha$'dan $2^\alpha$'ya götürüyordu, burada ise $\omega^\alpha$'ya götürür. Bir kesmede parçaların ordinalleri $\gamma < \alpha$'dır ve $2^\gamma \oplus 2^\gamma = 2^{\gamma + 1}$, $2^\alpha$'ya eşit olabilir. Yineleme, ordinali daha küçük olan bir öncül gerektirir ve $\omega^\gamma \oplus \omega^\gamma$ her zaman $\omega^\alpha$'nın altındadır. Art arda alınan sınırlar iki durumda da $\varepsilon_0$'ın altında kalır.

@fig:gent-names, küçük $h$'miz için $\mathsf{E} h$'nin üstündeki ilk adları gösterir.

::: figure fig:gent-names {fig=f13-gent-names width=1.0}
Küçük örneğin $\mathsf{E} h$ adı ve aşağıdan yukarıya doğru parçaları. Her kutuda bir ad, son kuralı ve ordinali vardır. Yukarı giden yoldaki kutuların ordinalleri daha küçüktür. $\mathsf{I}_C^3(\mathsf{E} \, \mathsf{Comb}(X))$ kutusu tarağın 3 numaralı dişini seçer.
:::

::: theorem thm:gent-names (Bir adın parçaları) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$\operatorname{End}$, $o$, $c$, $\operatorname{rule}$ ve $h, n \mapsto h[n]$ fonksiyonları ilkel özyinelemelidir. $\mathsf{PRA}$ her $h$ adı için şunları ispatlar:

1. $\operatorname{rule}(h)$ bir aksiyomsa $\operatorname{End}(h)$ bir aksiyomdur;
2. öbür bütün durumlarda $\operatorname{End}(h)$, kuralın esas formülü varsa onu içerir ve $\operatorname{End}(h[n])$'nin formülleri, $n$ numaralı öncülün yardımcı formülü dışında, $\operatorname{End}(h)$ içindedir;
3. her $n$ öncülü için $o(h[n]) \prec o(h)$ ve $c(h[n]) \le c(h)$ olur ve bir kesme formülünün rankı $c(h)$'den küçüktür.
:::

::: proof
*Fonksiyonlar.* $\operatorname{End}$, $o$ ve $c$, $h$ ifadesi üzerinde özyinelemeyle verilir; $\operatorname{rule}(h)$ ise $\operatorname{End}(h)$'ye ve ifadenin parçalarının kurallarına ihtiyaç duyar. $0, S, +, \cdot$ sembolleriyle yazılmış bir terimin değeri, kodunun ilkel özyinelemeli bir fonksiyonudur. $\mathsf{T}(A)$'da $A$'nın hangi parçasının doğru olduğunu bilmek gerekir. Aksiyomların önündeki niceleyiciler dışında, ortaya çıkan niceleyicili formüllerin biçimleri $\exists y \, (n = S(y))$, $\exists z \, (n + S(z) = m)$ ve $\forall z \, (n + S(z) \ne m)$'dir. Birincisi $n \ne 0$ ise, ikincisi $n < m$ ise, üçüncüsü $m \le n$ ise doğrudur ve tek tanık $n - 1$ ya da $m - n - 1$'dir. $h[n]$ için özyineleme, daha küçük $h'$ ifadelerinin $h'[m]$ parçalarına ihtiyaç duyar; burada $m$, $n$'dir, 0'dır, 1'dir ya da $h$ içinde yazılı bir sayıdır. Bu yüzden $h' \le h$ ve $m \le \max(n, h, 1)$ için bütün $h'[m]$'lerin bir tablosu hesaplanır ve bu bir ilkel özyinelemedir.

*Temel adlar.* Tablonun son dört satırı ve bir kuralla atılan adımlar için iddialar, tablonun gönderme yaptığı ispatlardaki hesaplardır. Bunlar sayılar ve formüller üzerinde tümevarımlardır. $\mathsf{F}(d, \sigma)$'yı bir aksiyomda kontrol ediyoruz, çünkü @lem:gent-finite ispatı orada bir $(\mathbb{N}, M)$ yapısı kullanmıştı. $\Lambda$, aksiyomun literalleri olsun ve $\Lambda$'daki hiçbir literalin değer biçiminin $X$'siz bir doğru literal olmadığını varsayalım. O zaman $t \ne u$, $\Lambda$ içinde olduğunda $t$ ile $u$'nun değerleri eşittir. @lem:focl-axioms içindeki $\sim$ bağıntısını kuran adımlar üzerinde tümevarımla, $t \sim u$ olan bütün terimlerin değerleri eşittir. O lemmanın birinci koşulu olanaksızdır, çünkü $\top$ doğrudur. İkinci koşulda $t = u$ doğru bir literal olurdu. Demek ki değerleri eşit olan $P(\vec t\,)$ ve $\neg P(\vec u)$ vardır. $P$, $<$ sembolü olsaydı bunlardan biri doğru olurdu. Demek ki $P$, $X$'tir ve değer biçimi $X(n)$ ile $\neg X(n)$'yi içerir. $d$'nin öbür kuralları için iddialar @lem:gent-finite lemmasından açıktır.

Şimdi işlemleri sırayla ele alıyoruz. İspat, $h$ ifadesi üzerinde bir tümevarımdır, dolayısıyla iddialar birinci işaretin altındaki adlar için geçerlidir. $\mathsf{PRA}$ içindeki bir tümevarım sınırsız niceleyiciye izin vermez. Bu yüzden ifadeler için bir $H$ sınırını ve bir $N$ sayısını sabitleyin ve iddiaları bütün $h \le H$ ve bütün $n \le \max(N, H, 1)$ için ispatlayın. Tümevarım, yukarıdaki tabloda olduğu gibi, yalnızca numaraları böyle olan parçaları kullanır.

*Terslenme.* $h' = \mathsf{I}_C^k(h)$ olsun. $\operatorname{rule}(h)$ bir aksiyomsa $\operatorname{End}(h)$ bir aksiyomdur ve literal olmayan $C$'ye ihtiyaç duymaz. Demek ki $\operatorname{End}(h')$ bir aksiyomdur. Esas formül $C$ ise $\operatorname{End}(h[k])$'de yalnızca $\operatorname{End}(h)$'nin formülleri ve $C_k$ vardır. Terslenmeden sonra yalnızca $\operatorname{End}(h')$'nün formülleri kalır. Ordinal için $o(h[k]) \prec o(h) = o(h')$ olur. Öbür bütün durumlarda esas formül $C$ değildir, dolayısıyla $\operatorname{End}(h')$ içindedir ve $h[n]$ ile $h$ için iddialar, $h'[n]$ ile $h'$ için olanları verir.

*İndirgeme.* $h' = \mathsf{R}_C(h_0, h_1)$ olsun. $c(h_0)$ ve $c(h_1)$'in en çok $c(h')$ olduğuna dikkat edin.

(a) Gösterilecek bir şey yoktur.

(b) $\operatorname{End}(\mathsf{I}_C^k(h_0))$'da $\operatorname{End}(h')$'nün formülleri ve $C_k$ vardır. $\operatorname{End}(h_1[0])$'da $\operatorname{End}(h_1)$'in formülleri ve $\neg C_k$ vardır, dolayısıyla $\mathsf{R}_C(h_0, h_1[0])$'ın son sekuentinde yalnızca $\operatorname{End}(h')$'nün formülleri ve $\neg C_k$ vardır. Bu, $C_k$ üzerinde bir kesme için doğru olandır. $o(h_1[0]) \prec o(h_1)$ olduğundan $o(h_1) \ne 0$'dır. Bu yüzden şunlar geçerlidir:
$$ o(h_0) \prec o(h_0) \oplus o(h_1) \qquad \text{ve} \qquad o(h_0) \oplus o(h_1[0]) \prec o(h_0) \oplus o(h_1) , $$
burada @prop:onot-arithmetization içindeki madde 2'yi kullandık. $c$ sayıları büyümez ve $\operatorname{rk}(C_k) < \operatorname{rk}(C) \le c(h')$'dür.

(c) $\operatorname{End}(h_1)$ bir aksiyomdur, $\operatorname{End}(h')$ değildir. Demek ki aksiyom $\neg C$ formülüne ihtiyaç duyar. $C$ doğru bir literalse $\neg C$ yanlıştır ve hiçbir aksiyom ona ihtiyaç duymaz. Bu yüzden $C = X(m)$'dir ve $X(m)$, $\operatorname{End}(h_1)$ içindedir. Bu formül $\neg C$ değildir, dolayısıyla $\operatorname{End}(h')$ içindedir. Böylece, $C$ de içinde olmak üzere, $\operatorname{End}(h_0)$'ın bütün formülleri $\operatorname{End}(h')$ içindedir. O zaman $\operatorname{End}(h_0)$ bir aksiyom değildir, dolayısıyla $\operatorname{rule}(h_0)$ da bir aksiyom değildir. $h_0$ için madde 2 ve 3, $h'$ için olanları verir, çünkü $o(h_0) \preceq o(h')$ ve $c(h_0) \le c(h')$'dür.

(d) $\operatorname{rule}(h_1)$'in esas formülü varsa bu formül $\neg C$ değildir. Demek ki $\operatorname{End}(h')$ içindedir. $\operatorname{End}(h'[n])$'nin formülleri, yardımcı formül dışında, $\operatorname{End}(h')$ içindedir. $o(h_1[n]) \prec o(h_1)$ olduğundan ordinal azalır. $\operatorname{rule}(h_1)$'in bir kesme formülünün rankı $c(h_1) \le c(h')$'nden küçüktür.

*Eleme.* $h' = \mathsf{E} h$ olsun. Önce $\operatorname{rule}(h)$'nin $C$ üzerinde bir kesme olduğunu varsayalım. O zaman $\operatorname{rk}(C) < c(h)$'dir, dolayısıyla $c(h') = c(h) - 1$ ve $\operatorname{rk}(C) \le c(h')$ olur. Parça $g = \mathsf{R}_C(\mathsf{E} h[0], \mathsf{E} h[1])$'dir ve şu geçerlidir:
$$ c(g) = \max \bigl( c(\mathsf{E} h[0]), \; c(\mathsf{E} h[1]), \; \operatorname{rk}(C) \bigr) \le c(h') . $$
$\operatorname{End}(h[0])$'da $\operatorname{End}(h)$'nin formülleri ve $C$, $\operatorname{End}(h[1])$'de $\operatorname{End}(h)$'nin formülleri ve $\neg C$ vardır. Demek ki $\operatorname{End}(g)$'de yalnızca $\operatorname{End}(h)$'nin formülleri vardır. $\omega^{o(h[0])}$ ve $\omega^{o(h[1])}$ ordinallerinin ikisi de $\omega^{o(h)}$'nin altındadır, doğal toplamları da öyledir (@prop:onot-arithmetization içindeki madde 3). Öbür bütün durumlarda kural $h$'ninkidir ve kesme değildir. $\omega^x$ kesin monoton olduğundan ordinal azalır.
:::

Eleme, rankı ne olursa olsun her kesmeye etki eder. Küçük ranklı bir formül üzerindeki kesme de ortadan kalkar ve (b) durumu yerine rankı daha da küçük olan kesmeler koyar. Bir literal üzerindeki kesme yerine yeni bir kesme bırakmaz, çünkü (b) durumu ortaya çıkamaz. Demek ki $c$ sayısı, 0 olana kadar her $\mathsf{E}$ işareti için bir azalır. $c(h) = 0$ ise $h$'nin üstündeki hiçbir adın kuralı bir kesme değildir.

::: example ex:gent-names (Kesmesiz küçük ad)
@eq:gent-small-name içindeki $h$ adı için $c(h) = 2$'dir, çünkü $\operatorname{rk}(C) = 1$'dir. Demek ki $\mathsf{E}\mathsf{E} h$'de kesme yoktur. Ondan yukarı çıkıyor ve her kuralda birinci öncülü alıyoruz. Sonraki kısmın programı şu listeyi verir.

| Adım | Son kural | Ordinal |
| --- | --- | --- |
| 0 | yineleme | $\omega^{\omega^{\omega + 1}}$ |
| 1 | yineleme | $\omega^{\omega^\omega + \omega}$ |
| 2 | yineleme | $\omega^{\omega^\omega + 1} + \omega^{\omega^\omega}$ |
| 3 | vardır, 2 sayısı | $\omega^{\omega^6}$ |
| 4 | ve | $\omega^{\omega^5}$ |
| 5 | vardır, 1 sayısı | $\omega^{\omega^4}$ |
| 6 | ve | $\omega^{\omega^3}$ |
| 7 | vardır, 0 sayısı | $\omega^{\omega^2}$ |
| 8 | ve | $\omega^\omega$ |
| 9 | aksiyom | $\omega$ |

Adım 0'ın adı $\mathsf{E}\mathsf{E} h$'dir. $\mathsf{E} h$'nin son kuralı bir yinelemedir ve dıştaki $\mathsf{E}$ onu aktarır. Demek ki adım 1'in adı $\mathsf{E} \, \mathsf{R}_C(\mathsf{E} \, \mathsf{Comb}(X), \mathsf{E} \, \mathsf{Ex}^3(\mathsf{Id}(X(3))))$'tür. Dıştaki $\mathsf{E}$'nin altında şimdi, (b) durumu gereğince, $X(3)$ üzerinde bir kesme vardır. Dıştaki $\mathsf{E}$ onu bir indirgemeye daha dönüştürür ve adım 2'nin adı şudur:
$$ \mathsf{R}_{X(3)} \bigl( \mathsf{E} \, \mathsf{I}_C^3 (\mathsf{E} \, \mathsf{Comb}(X)) , \; \mathsf{E} \, \mathsf{R}_C(\mathsf{E} \, \mathsf{Comb}(X), \mathsf{E} \, \mathsf{Id}(X(3))) \bigr) . $$
Parantez içindeki sağ adın son sekuenti bir aksiyomdur ve bu aksiyom $\neg X(3)$'e ihtiyaç duyar. Bu, (c) durumudur; kural ve parçalar sol addan gelir. Orada terslenme ω-kuralıyla karşılaşır ve bir yinelemeyle cevap verir. Parçası 3 numaralı dişe aittir. Adım 3-9, yükseklikleri $6, 5, \dots, 0$ olan bu dişten geçer. Adım 9'un son sekuenti $X(0), X(3), \neg X(0)$'dır.
:::

Ordinaller ağacın yüksekliğinden çok daha büyüktür. Bunun zararı yoktur. Yalnızca her adımda azalmaları ve bir makinenin onları hesaplayabilmesi gerekir.

## Peano aritmetiğinin tutarlılığı

$\mathrm{Prf}_{\mathsf{PA}}(p, \ulcorner A \urcorner)$ formülü, $p$'nin $A$'nın $\mathsf{PA}$ içindeki bir ispatının kodu olduğunu söyler (@eq:hilp-prf). Bölüm 1'deki gibi, $\mathrm{Con}_{\mathsf{PA}}$'da $\bot$'nin yerine $0 = 1$ kullanabiliriz.

::: theorem thm:gent-consistency (Gentzen teoremi) {lean="none: Mathlib has no theory PRA"}
$\mathsf{PRA}$'nın, şunu sağlayan bir $d$ fonksiyon sembolü vardır:
$$ \mathsf{PRA} \vdash \; \mathrm{Prf}_{\mathsf{PA}}(p, \ulcorner 0 = 1 \urcorner) \rightarrow \operatorname{Code}(d(p, i)) \wedge d(p, i + 1) \prec d(p, i) . $$ {#eq:gent-descent}
Demek ki $\mathsf{PRA}$, $d$ için iniş ilkesiyle (@def:onot-descent) birlikte $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlar.
:::

::: proof
$p$, $0 = 1$'in $\mathsf{PA}$ içindeki bir ispatı olsun. @prop:gent-calculus sonrasındaki açıklama gereğince ilkel özyinelemeli bir fonksiyon, $\mathsf{PA}$'nın $B_1, \dots, B_k$ aksiyomlarını ve $\neg B_1, \dots, \neg B_k, 0 = 1$'in sonlu bir $e$ türetimini bulur. $\sigma$, $e$ içinde geçen her serbest değişkenin yerine 0 koysun. @thm:gent-embedding ispatındaki gibi, $\mathsf{T}(B_j)$ ve $\mathsf{Ind}(B_j)$ adlarıyla aksiyomları birbiri ardından kesin. Bu, son sekuentinde $\bar{0} = \bar{1}$'den başka formül olmayan bir $g$ adı verir. Şimdi şöyle tanımlayın:
$$ h_0 = \mathsf{E} \cdots \mathsf{E} \, g \;\; \text{burada } c(g) \text{ tane } \mathsf{E} , \qquad h_{i + 1} = h_i[0] , \qquad d(p, i) = o(h_i) . $$
$p$, $0 = 1$'in bir ispatı değilse $d(p, i) = 0$ olsun. @thm:gent-names gereğince $d$ ilkel özyinelemelidir.

$c(h_i) = 0$ olduğunu ve $\operatorname{End}(h_i)$'de $\bar{0} = \bar{1}$'den başka formül olmadığını $i$ üzerinde tümevarımla gösteririz. $i = 0$ için bu, $h_0$'ın seçimi gereğince geçerlidir. $i$ için geçerli olduğunu varsayalım ve $\operatorname{rule}(h_i)$'ye bakalım.

1. Bir aksiyom değildir, çünkü $\bar{0} = \bar{1}$, $X$'siz yanlış bir literaldir.
2. $\wedge$, $\vee$, $\forall$ ya da $\exists$ için bir kural değildir. Esas formülü $\operatorname{End}(h_i)$ içinde olurdu, orada ise yalnızca literaller vardır.
3. Bir kesme değildir. Kesme formülünün rankı $c(h_i) = 0$'dan küçük olurdu.

Demek ki bu kural, yineleme kuralıdır. @thm:gent-names gereğince $h_{i + 1} = h_i[0]$ adı iddiayı yine sağlar ve $o(h_{i + 1}) \prec o(h_i)$ olur. İddia $p$ ve $i$'ye göre ilkel özyinelemelidir, dolayısıyla bu, $\mathsf{PRA}$'nın izin verdiği bir tümevarımdır. Bu, @eq:gent-descent formülünü ispatlar.

$d$ için iniş ilkesi, her $p$ için, $d(p, i)$ ya da $d(p, i + 1)$'in kod olmadığı ya da $d(p, i + 1) \prec d(p, i)$'nin yanlış olduğu bir $i$ bulunduğunu söyler. Demek ki hiçbir $p$, $0 = 1$'in bir ispatı değildir.
:::

$0 = 1$'in bir ispatı, ordinaller azalırken sonsuza kadar her adımda “yineleme” diyen bir makine verirdi. İspat hiçbir sonsuz nesne kullanmaz ve çok niceleyicili formüllerin doğruluğunu kullanmaz. Böyle formüller yalnızca, üzerinde bir programın çalıştığı sonlu ifadelerdir. $\mathsf{PRA}$'nın ötesine geçen tek şey, bu kod dizisinin sonsuza kadar azalamayacağını söyleyen cümledir. İspat $\mathsf{PA}(X)$ için de aynı biçimde geçerlidir.

::: corollary cor:gent-not-provable ($\mathsf{PA}$'nın ispatlamadığı) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$\mathsf{PA}$'nın tutarlı olduğunu varsayalım.

1. $\mathsf{PA}$, @thm:gent-consistency teoreminin $d$ fonksiyonu için iniş ilkesini ispatlamaz. $\mathsf{PRA}$ da onu ispatlamaz.
2. Aritmetiğin $X$'siz, ama belki başka bir serbest değişkeni daha olan öyle bir $D(x)$ formülü vardır ki $\mathsf{PA}$, $\mathrm{TI}(\varepsilon_0, D)$'yi ispatlamaz.
:::

::: proof

1. $\mathsf{PA}$, @def:hilp-contains-pra anlamında $\mathsf{PRA}$'yı içerir. $\mathsf{PA}$, $d$ için iniş ilkesinin çevirisini ispatlasaydı @thm:gent-consistency gereğince $\mathrm{Con}_{\mathsf{PA}}^{\circ}$'i ispatlardı. Bu, @thm:hilp-second ile çelişir. $\mathsf{PRA}$ ilkeyi ispatlasaydı $\mathsf{PA}$ onun çevirisini ispatlardı.
2. $d$ fonksiyonu için @lem:onot-ti-descent lemmasının $D$ formülünü alın. $\mathsf{PA}$, $\mathrm{TI}(\varepsilon_0, D)$ aksiyomuyla birlikte $d$ için iniş ilkesini ispatlar. Madde 1 gereğince bu aksiyom bir teorem değildir.
:::

Bunu bölümün öbür parçalarıyla karşılaştırın. @thm:gent-lower, $\mathsf{PA}$'nın $\varepsilon_0$'ın altındaki tek tek her $\alpha$ için $\mathrm{TI}(\alpha, D)$'yi ispatladığını söyler. @thm:gent-ordinal, $\mathsf{PA}(X)$'in $\mathrm{TI}(\varepsilon_0, X)$'i ispatlamadığını söyler ve ispatı eksiklik teoremini kullanmaz. Bu sonuç ise aritmetiğin tek bir $D$ formülü hakkındadır ve bu, teoremin söylediğinden fazladır. @fig:gent-square sonuçları bir araya getirir.

::: figure fig:gent-square {fig=f13-gent-square width=1.0}
$\mathsf{PA}$'nın ispatladığı ve ispatlamadığı. Üst satırda tek tek her durumu ispatlar: solda @thm:gent-lower, sağda @lem:hilp-computes gereğince. Alt satırda bütün durumlar tek bir cümlede toplanır ve $\mathsf{PA}$ bunu ispatlamaz. Nedenleri şu ikisidir: @cor:gent-not-provable ve @thm:hilp-second. Ok, @thm:gent-consistency teoremidir.
:::

::: pitfall pit:gent-what-is-proved (Ne ispatlandı?)
@thm:gent-consistency, $\mathsf{PA}$'nın hiçbir varsayım olmadan tutarlı olduğunu söylemez. Tutarlılığın tek bir ilkeden çıktığını söyler ve bunun büyük bir kısmı $\mathsf{PRA}$ içinde ispatlanır. Kodların iyi sıralı olduğunu @thm:onot-order-type içinde ispatladık, ama bu kümeler teorisinde bir ispattı. Yukarıdaki sonuç gereğince, $\mathsf{PA}$ tutarlıysa ilkenin hiçbir ispatı $\mathsf{PA}$ içinde yapılamaz. @thm:hilp-second gereğince $\mathsf{PA}$'nın tutarlı olduğunun her ispatı, $\mathsf{PA}$'nın ispatlamadığı bir şey kullanır. Gentzen'in ispatı neyin yeterli olduğunu tam olarak gösterir: tek bir hesaplanabilir fonksiyon hakkında tek bir cümle.
:::

::: check chk:gent-names

1. $\mathsf{E}\mathsf{E}\,\mathsf{Id}(\forall x \, X(x))$'in son kuralını ve parçalarını verin. Ordinali nedir?
2. $C$ bir literalse (b) durumu neden olanaksızdır?
3. @thm:gent-consistency ispatında $\operatorname{End}(h_0)$ neden $\mathsf{PA}$'nın bir aksiyomunun değillemesini içermez?
4. $o(\mathsf{E} h)$, $o(h)$ olsaydı ispatın hangi adımı geçersiz olurdu?
:::
