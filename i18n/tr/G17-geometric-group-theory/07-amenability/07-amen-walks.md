---
title: Rastgele yürüyüşler
source: content/G17-geometric-group-theory/07-amenability/07-amen-walks.md
source_hash: "d4341e1c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yürüyüşçü Cayley çizgesinin $1$ köşesinde duruyor. Her adımda, her biri aynı olasılıkla olmak üzere $|S|$ üreteçten birini seçer ve $x$ köşesinden $xs$ köşesine gider. Düzlem kafesinde tekrar tekrar geri döner. Ağaçta ise $1$'den uzaklaşan üç yol, geri dönen yalnız bir yol vardır.

::: definition def:amen-walk (Grup üzerinde basit rastgele yürüyüş)
Bir $G$ grubu ve $S$ için **grup üzerinde basit rastgele yürüyüş** (simple random walk on a group) $X_0 = 1$ ile başlar ve $X_n = s_1s_2 \cdots s_n$ ile verilir. Burada $s_i$ harfleri $S$ kümesinden bağımsız ve düzgün dağılımla seçilir. Buna göre
$$ p_n(x) = P(X_n = x) = \frac{1}{|S|^n} \, \big| \{ (s_1, \dots, s_n) \in S^n : s_1 \cdots s_n = x \} \big| . $$ {#eq:amen-walk}
$p_n(1)$ sayısı, $n$ adımdan sonraki *dönüş olasılığı*dır.
:::

$\delta_x$, $x$ noktasında $1$, diğer bütün noktalarda $0$ olan fonksiyon olsun. Özel olarak $\delta_1$, grubun $1$ elemanına aittir. @eq:amen-average gereğince $(A^n\delta_1)(x)$, $xs_1 \cdots s_n = 1$ olması olasılığıdır, yani $p_n(x^{-1})$ sayısıdır. $s_1 \cdots s_n$ kelimesini ters harflerle sondan başa okuyun. $S$ simetrik olduğu için bu, $p_n(x^{-1}) = p_n(x)$ olduğunu gösterir. Dolayısıyla
$$ p_n(x) = (A^n\delta_1)(x) , \qquad p_n(1) = \langle A^n\delta_1, \delta_1 \rangle . $$ {#eq:amen-return}
$\mathbb{Z}^2$ ya da $F_2$ grubununki gibi iki parçalı bir Cayley çizgesinde, tek sayıda adımdan sonra dönüş yoktur. Bu yüzden çift sayılara bakarız.

::: example ex:amen-return-free (Serbest grupta dönüşler)
$F_2$ grubunda uzunluğu $2$ ve değeri $1$ olan $4$ kelime vardır. $4$ uzunluğu için $28$ kelime vardır: $|sts'| = 1$ olan $sts'$ kelimesinden sonra son harf bellidir. $t = s^{-1}$ ise $s'$ serbesttir ve bu $16$ kelime verir. $t \neq s^{-1}$ ise $4 \cdot 3$ seçim vardır ve $s' = t^{-1}$ olur. $6$ uzunluğu için $232$ kelime vardır. Dönüş olasılıkları şunlardır:
$$ p_2(1) = \tfrac{4}{16} = \tfrac14 , \qquad p_4(1) = \tfrac{28}{256} = \tfrac{7}{64} , \qquad p_6(1) = \tfrac{232}{4096} . $$
$\mathbb{Z}^2$ grubunda bu sayılar $4$, $36$ ve $400$'dür.
:::

::: theorem thm:amen-return (Dönüş olasılıkları normu verir)
$p_{2n}(1)^{1/2n}$ dizisi yakınsar ve
$$ \lim_{n \to \infty} p_{2n}(1)^{1/2n} = \|A\| . $$ {#eq:amen-return-limit}
Buna göre $G$ ancak ve ancak $p_{2n}(1)$ dönüş olasılıkları üstel olarak azalmıyorsa amenabldır.
:::

$\langle A^{2n}\delta_1, \delta_1 \rangle$ sayısı en çok $\|A\|^{2n}$ olur. Teoremin özü öbür yöndür: bir vektör, $\delta_1$, normun tamamını görmelidir. Bu işe yarar, çünkü bütün $\delta_x$ vektörleri birbirine benzer.

::: proof
$f \in \ell^2(G)$ için $r_n(f) = \|A^nf\|$ olsun. $A$ öz-eşlenik olduğu için $\|A^nf\|^2 = \langle A^{n-1}f, A^{n+1}f \rangle$ olur, dolayısıyla
$$ r_n(f)^2 \leq r_{n-1}(f) \, r_{n+1}(f) \qquad \text{şu değerler için: } n \geq 1 . $$ {#eq:amen-convex}
$Af \neq 0$ ise hiçbir $r_n(f)$ sayısı $0$ değildir: $r_{n+1}(f) = 0$ eşitliğinden ve @eq:amen-convex eşitsizliğinden $r_n(f) = 0$ elde ederiz ve böyle devam ederek $r_1(f) = 0$ eşitliğine kadar ineriz. Bu durumda @eq:amen-convex, $r_{n+1}(f) / r_n(f)$ oranlarının arttığını söyler.

*Limit.* $A\delta_1 \neq 0$ ve $r_n(\delta_1)^2 = \langle A^{2n}\delta_1, \delta_1 \rangle = p_{2n}(1)$ olur. $r_{n+1}(\delta_1) / r_n(\delta_1)$ oranları artar ve en çok $\|A\|$ olur. $r \leq \|A\|$ bunların limiti olsun. $r_0(\delta_1) = 1$ olduğu için $r_n(\delta_1)$ sayısı ilk $n$ oranın çarpımıdır. Dolayısıyla $r_n(\delta_1) \leq r^n$ ve $r_n(\delta_1)^{1/n} \to r$ olur. Bu, $p_{2n}(1)^{1/2n} \to r$ demektir.

*Limit fazla küçük değildir.* Sonlu destekli her $f$ için $\|Af\| \leq r\|f\|$ olduğunu gösteriyoruz. Bu, $\|A\| \leq r$ verir. $A$ operatörü $(g \cdot f)(x) = f(g^{-1}x)$ ötelemeleriyle değişmelidir, çünkü bunlar öbür taraftan etki eder. Ötelemeler normları değiştirmez ve $x \cdot \delta_1 = \delta_x$ olur. Dolayısıyla her $x$ için $r_n(\delta_x) = r_n(\delta_1) \leq r^n$ olur. $f = \sum f(x)\delta_x$ için üçgen eşitsizliği şunu verir:
$$ r_n(f) \leq \sum_x |f(x)| \, r_n(\delta_x) \leq C r^n , \qquad C = \sum_x |f(x)| . $$
$\|Af\| = q\|f\|$ ve $q > r$ olduğunu varsayalım. O zaman ilk oran $r_1(f) / r_0(f)$, $q$ sayısına eşittir ve sonraki oranlar en az $q$ olur. Dolayısıyla $r_n(f) \geq q^n\|f\|$ olur ve bu, büyük $n$ için $Cr^n$ sayısından fazladır. Bu bir çelişkidir.

*Amenabl gruplar.* @thm:amen-kesten gereğince $G$ ancak ve ancak limit $1$ ise amenabldır. Limit $1$'den küçükse $p_{2n}(1) \leq \|A\|^{2n}$ üstel olarak azalır.
:::

Buna göre $F_2$ için $2n$ adımdan sonra evde olma olasılığı en çok $(\frac34)^n$ olur ve $\frac34$ tabanı kesindir. $\mathbb{Z}$ için bu olasılık yaklaşık $1/\sqrt{\pi n}$ kadardır (@exr:amen-return-integers). $L_2$ grubunda bir yuvardaki köşe sayısı üstel olarak büyür, yine de dönüş olasılığı üstel olarak küçük değildir, çünkü $L_2$ amenabldır. @fig:amen-return, köklerin bu grupları birbirinden ne kadar yavaş ayırdığını gösteriyor.

::: figure fig:amen-return {fig=g17-amen-return width=1.0}
Kesin sayımlardan elde edilen $p_{2n}(1)^{1/2n}$ kökleri: $\mathbb{Z}^2$ grubunun $\pm e_1, \pm e_2$ üreteçleri için, Heisenberg grubunda $x^{\pm 1}, y^{\pm 1}$ için, $L_2$ grubunda $a, t^{\pm 1}$ için ve $F_2$ grubunun tabanı için. Dizilerin üçü $1$'e gider. $F_2$ için olan dizi $\frac{\sqrt3}{2}$ sayısına, yani yatay kesikli doğruya gider.
:::

::: check chk:amen-walks
1. Her grup ve her simetrik $S$ için $p_2(1)$ sayısını hesaplayın.
2. $G$ sonlu ve $S = G$ olsun. Bütün $n \geq 1$ için $p_n(1)$ sayısını hesaplayın ve @eq:amen-return-limit eşitliğini kontrol edin.
3. $F_2$ için ilk kökler $0.5$, $0.5751$ ve $0.6197$'dir. Bunlar $\|A\|$ hakkında neyi ispatlar? Sonlu sayıda kök, bir grubun amenabl olmadığını ispatlayabilir mi?
:::
