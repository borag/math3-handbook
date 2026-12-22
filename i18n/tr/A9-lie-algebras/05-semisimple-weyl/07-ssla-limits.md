---
title: "Teoremin geçersiz olduğu yer"
source: content/A9-lie-algebras/05-semisimple-weyl/07-ssla-limits.md
source_hash: "c251b914"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Weyl teoreminin üç varsayımı vardır: $L$ yarı basittir, karakteristik $0$'dır ve boyut sonludur. Bunlardan herhangi biri olmadan teorem yanlıştır.

## Yarı basit olmayan bir cebir

::: example ex:ssla-no-complement ($e$'nin gerdiği doğru)
$L = \mathbb{C}e \subseteq \mathfrak{b}_2$, $e = E_{12}$ ile $\mathbb{C}^2$ üzerinde etki etsin. $W = \mathbb{C}e_1$ doğrusu bir alt modüldür. $b \neq 0$ olmak üzere $u = ae_1 + be_2$ başka bir doğruyu gersin. O zaman $eu = be_1$, $\mathbb{C}u$'nun içinde değildir. Demek ki $W$'den başka değişmez doğru yoktur (@fig:ssla-no-complement) ve $W$'nin tümleyeni yoktur. Aynısı $\mathfrak{b}_2$'nin tamamı için de geçerlidir.
:::

::: figure fig:ssla-no-complement {fig=a9-ssla-no-complement width=0.75}
$e$'nin $\mathbb{C}^2$ üzerindeki etkisi, gerçek düzlemde çizilmiş olarak. $e$ operatörü her $u = ae_1 + be_2$'yi $be_1$'e gönderir. Yatay doğru değişmezdir. Başka üç doğru çizilmiştir ve her birinin üzerinde $eu$ oku doğrudan ayrılır.
:::

Aslında Weyl teoreminin karşıtı doğrudur. $L \neq 0$ ise ve $\mathbb{C}$ üzerinde sonlu boyutlu her modülün her alt modülünün bir tümleyeni varsa $L$ yarı basittir (@exr:ssla-converse).

## Karakteristik $p$

::: example ex:ssla-char-p (Derecesi $p$ olan polinomlar)
$k$'nin karakteristiği $p > 0$ olsun ve $V$, $k[X, Y]$'deki $p$. dereceden homojen polinomların uzayı olsun. $\mathfrak{sl}_2(k)$ cebiri şu türetmelerle etki eder:
$$ e = X\partial_Y, \qquad f = Y\partial_X, \qquad h = X\partial_X - Y\partial_Y . $$
$\partial_X X^p = pX^{p-1} = 0$ ve $\partial_Y Y^p = 0$ olduğundan $X^p$ ve $Y^p$'nin gerdiği $W$ uzayı aşikâr bir alt modüldür. Şimdi
$$ e(X^{p-1}Y) = X^p, \qquad f(XY^{p-1}) = Y^p . $$
Bir $U$ alt modülüyle $V = W \oplus U$ olduğunu varsayın ve $X^{p-1}Y = w + u$ yazın. O zaman $X^p = ew + eu = eu \in U$ olur. Ama $X^p \in W$ ve $X^p \neq 0$'dır, bu bir çelişkidir. Demek ki $W$'nin tümleyeni yoktur.
:::

Bu, her $p$ asalı için işler. $p > 2$ için $\mathfrak{sl}_2(k)$ cebiri basittir (@thm:lalg-sl2-simple), dolayısıyla nedeni karakteristiktir. @exr:sltw-char-three, $p = 3$ için olan modülü ele alır. $p = 3$ için ispatımızın bozulan bir adımını görebiliriz. $c_V$'nin izi $k$'de $\dim L = 3 = 0$'dır, dolayısıyla @lem:ssla-codim-one lemmasındaki $\lambda \dim W = \dim L$ eşitliği artık $\lambda \neq 0$ vermez. Cartan ölçütü de karakteristik $p$'de geçerli değildir.

## Sonsuz boyut

::: example ex:ssla-infinite (Sonsuz boyutlu bir modül)
$V$'nin $\mathbb{C}$ üzerindeki tabanı $w_0, w_1, w_2, \dots$ olsun ve şunları koyun:
$$ hw_i = -2iw_i, \qquad fw_i = (i + 1)w_{i+1}, \qquad ew_i = (1 - i)w_{i-1}, $$
burada $w_{-1} = 0$'dır. Bunlar, $m = 0$ için, sonu olmayan @eq:ssla-vm kurallarıdır. $[e, f] = h$ olduğunu kontrol edelim. $efw_i = -(i + 1)iw_i$ ve $few_i = (1 - i)iw_i$'dir ve fark $-2iw_i$'dir. Öteki iki bağıntı geçerlidir, çünkü $e$ ve $f$, $h$'nin $-2i$ özdeğerini $2$ ve $-2$ kadar kaydırır. Demek ki $V$, $\mathfrak{sl}_2$'nin bir modülüdür.

$ew_1 = 0$ olduğundan $w_1, w_2, \dots$'nin gerdiği $W$ uzayı bir alt modüldür. Bir tümleyenin boyutu $1$ olurdu, dolayısıyla aşikâr bir modül olurdu. Ama $f$, $V$ üzerinde birebirdir ve hiçbir doğru üzerinde $0$ olarak etki etmez. Demek ki $W$'nin tümleyeni yoktur.
:::

Bölüm 11 bu tür modülleri her yarı basit cebir için inceler. Burada $ef + \tfrac12h^2 + fe$, $V$'nin tamamı üzerinde $0$'dır, dolayısıyla $W$'yi bölüm modülünden ayıramaz.

## Levi teoremi ve Ado teoremi

Sonlu boyutlu genel bir $L$ Lie cebirinin $\operatorname{Rad} L$ çözülebilir ideali vardır ve $L/\operatorname{Rad} L$ bölüm cebiri ya $0$'dır ya da yarı basittir.

Levi teoremi, karakteristiği $0$ olan bir cisim üzerinde şu eşitliği sağlayan bir $S$ alt cebiri olduğunu söyler:
$$ L = S \oplus \operatorname{Rad} L \quad \text{vektör uzayları olarak} . $$ {#eq:ssla-levi}
Demek ki $S$, $L/\operatorname{Rad} L$'ye izomorftur. Genel olarak $S$ bir ideal değildir (@ex:nsol-levi-affine). Bu teoremi ispatlamıyoruz, ama bu bölümle nasıl bağlantılı olduğunu gösterebiliriz.

$L$, $\mathbb{C}$ üzerinde olsun ve $R = \operatorname{Rad} L$'nin değişmeli olduğunu varsayın. $S_0 = L/R$ olsun. Her sınıfın bir temsilcisini veren bir $\sigma : S_0 \to L$ doğrusal dönüşümü seçin. $R$ uzayı $xr = [\sigma(x), r]$ ile bir $S_0$-modülüdür. $R$ değişmeli olduğundan bu, $\sigma$'ya bağlı değildir. Şu dönüşümün
$$ \omega(x, y) = [\sigma(x), \sigma(y)] - \sigma([x, y]) $$
değerleri $R$'nin içindedir. $\sigma$'yı, $\omega$ sıfır olacak biçimde değiştirmek istiyoruz, çünkü o zaman $\sigma(S_0)$ bir alt cebirdir. Jacobi özdeşliği $\omega$ üzerine bir koşul verir ve sıradaki lemma bu koşulun yeterli olduğunu söyler.

Whitehead'in ikinci lemması şunu söyler. $S_0$, karakteristiği $0$ olan bir cisim üzerinde yarı basit bir Lie cebiri ve $R$ sonlu boyutlu bir modül olsun. $\omega : S_0 \times S_0 \to R$ çift doğrusal olsun, $\omega(x, x) = 0$ olsun ve şu eşitlik geçerli olsun:
$$ x\omega(y, z) + y\omega(z, x) + z\omega(x, y) = \omega([x, y], z) + \omega([y, z], x) + \omega([z, x], y) . $$
O zaman şu eşitliği sağlayan bir $g : S_0 \to R$ doğrusal dönüşümü vardır:
$$ \omega(x, y) = xg(y) - yg(x) - g([x, y]) . $$ {#eq:ssla-whitehead-two}

Bu $g$ ile $\sigma' = \sigma - g$ koyun. O zaman $[\sigma'(x), \sigma'(y)] = [\sigma(x), \sigma(y)] - xg(y) + yg(x)$'tir ve @eq:ssla-whitehead-two gereğince bu, $\sigma'([x, y])$'dir. Demek ki $\sigma'(S_0)$ bir alt cebirdir ve @eq:ssla-levi geçerlidir. $\dim L$ üzerinden bir tümevarım o zaman $R$'nin değişmeli olmadığı durumu verir. İkinci lemmanın ispatı da bir Casimir elemanı kullanır. [@jacobson1962, Bölüm III] Whitehead'in iki lemmasını ve Levi teoremini ispatlar.

Ado teoremi, karakteristiği $0$ olan bir cisim üzerinde sonlu boyutlu her $L$ Lie cebirinin sonlu boyutlu sadık bir modülü olduğunu söyler. Demek ki $L$, bir $\mathfrak{gl}_n$'nin bir alt cebirine izomorftur. Yarı basit $L$ için olduğu gibi, $L$'nin merkezi $0$ olduğunda adjoint modül sadıktır. Güçlük, merkezi olan bir cebirdedir. Bir ispatı [@jacobson1962, Bölüm VI] kaynağındadır.

::: check chk:ssla-limits
1. $L = \mathbb{C}h$ bir modül üzerinde köşegenleştirilebilir bir operatörle etki etsin. Her alt modülün bir tümleyeni var mıdır?
2. $p = 2$ ile @ex:ssla-char-p örneğinde $e$ ve $f$'nin $X^2, XY, Y^2$ tabanındaki matrislerini yazın.
3. $\mathfrak{gl}_n(\mathbb{C})$ için @eq:ssla-levi eşitliğindeki gibi bir $S$ alt cebiri bulun.
:::
