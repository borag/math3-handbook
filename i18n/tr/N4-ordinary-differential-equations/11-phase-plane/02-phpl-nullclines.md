---
title: Sıfır eğimli eğriler ve bölgeler
source: content/N4-ordinary-differential-equations/11-phase-plane/02-phpl-nullclines.md
source_hash: "7aebbf5c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Denge noktaları ve türleri, portreyi birkaç noktanın yakınında anlatır. Sıfır eğimli eğriler ise portreyi her yerde kaba düzeyde anlatır: düzlemi bölgelere keserler ve her bölgede alan sabit bir kadrana doğru bakar. Çoğu zaman her yörüngenin nereye gittiğine karar vermek için bu yeterlidir.

::: definition def:phpl-nullcline (Sıfır eğimli eğri)
@eq:phpl-system sistemi için $\{ f = 0 \}$ kümesine $x'$ değerinin **sıfır eğimli eğri**si (nullcline), $\{ g = 0 \}$ kümesine de $y'$ değerinin sıfır eğimli eğrisi denir.
:::

::: lean def:phpl-nullcline
:::

Denge noktaları, iki sıfır eğimli eğrinin kesiştiği noktalardır. $x'$ değerinin sıfır eğimli eğrisi üzerinde $(0, g)$ alanı düşeydir, $y'$ değerinin sıfır eğimli eğrisi üzerinde ise yataydır. Bölüm 1 aynı fikri tek bir denklem için kullanmıştı: orada eğimi $0$ olan izoklin, çözümlerin yatay olduğu eğridir.

$U$, $W$ kümesinin iki sıfır eğimli eğriden hiçbirinin üzerinde olmayan noktalarının kümesi olsun. $U$ açıktır ve $U$'nun her bağlantılı bileşeni $R$ üzerinde $f$ ve $g$ fonksiyonlarının sıfırı yoktur. $R$ içindeki yollar boyunca ara değer teoremine göre bunların her biri $R$ üzerinde tek bir işareti korur. Yani $R$ içinde alan tek bir açık kadrana doğru bakar: $f > 0$ ve $g > 0$ olan yerde sağ üste, $f < 0$ ve $g > 0$ olan yerde sol üste, vb. $R$ içindeki her yörünge boyunca iki koordinat da monotondur.

::: proposition prop:phpl-monotone (Bir bölgedeki sınırlı yörüngeler yakınsar)
$R$, $U$'nun bir bağlantılı bileşeni olsun ve $\mathbf{x}$, tüm $t \ge t_0$ için $\mathbf{x}(t) \in R$ olan ve yörüngesi sınırlı bulunan @eq:phpl-system sisteminin bir çözümü olsun. O zaman $t \to \infty$ iken $\mathbf{x}(t)$, $R$'nin kapanışındaki bir $\mathbf{p}$ noktasına yakınsar. $\mathbf{p} \in W$ ise $\mathbf{p}$ bir denge noktasıdır.
:::

::: proof
$t \ge t_0$ için $\mathbf{x}(t)$'nin iki koordinatı da monoton ve sınırlıdır, bu yüzden yakınsarlar ve $\mathbf{x}(t) \to \mathbf{p}$ olur; $\mathbf{p}$ de $R$'nin kapanışındadır. $\mathbf{p} \in W$ olsun ve $f(\mathbf{p}) = c \ne 0$ varsayalım. Süreklilikten, yeterince büyük tüm $t$ için $|f(\mathbf{x}(t)) - c| < |c|/2$ olur ve o zaman şu eşitsizlik elde edilir:
$$ \big| x(t + 1) - x(t) \big| = \Big| \int_t^{t + 1} f(\mathbf{x}(s)) \, ds \Big| \ge \frac{|c|}{2} , $$
Bu, $x(t)$'nin yakınsamasıyla çelişir. Demek ki $f(\mathbf{p}) = 0$ ve aynı biçimde $g(\mathbf{p}) = 0$.
:::

Aynı ispat, sık kullanacağımız genel bir gerçeği gösterir: bir çözüm $t \to \infty$ iken $W$'nin bir noktasına yakınsıyorsa, o nokta bir denge noktasıdır.

## Rekabet eden türler

Bölüm 9, aynı besin için rekabet eden iki türü kapalı $x, y \ge 0$ kadranında şu sistemle inceler:
$$ x' = x (3 - x - 2y) , \qquad y' = y (2 - x - y) , $$ {#eq:phpl-competition}
Eksenler değişmezdir: bir anda $x = 0$ ise teklikten dolayı her zaman $x = 0$'dır. Dolayısıyla açık kadran da değişmezdir. Denge noktaları $(0, 0)$, $(3, 0)$, $(0, 2)$ ve $(1, 1)$'dir. Jacobi matrisleri $(0, 0)$'da kararsız bir düğüm, $(3, 0)$ ve $(0, 2)$'de kararlı düğümler, $(1, 1)$'de ise özdeğerleri $-1 \pm \sqrt{2}$ olan bir eyer verir.

::: example ex:phpl-competition (Sıfır eğimli eğriler kazananı belirler)
Açık kadranda $x'$ değerinin sıfır eğimli eğrisi $x + 2y = 3$ doğrusu, $y'$ değerinin sıfır eğimli eğrisi ise $x + y = 2$ doğrusudur. Bunlar $(1, 1)$ noktasında kesişir ve kadranı, @fig:phpl-nullclines içindeki gibi dört bölgeye keser. İki doğrunun da altında alan sağ üste, iki doğrunun da üstünde sol alta bakar.

$(1, 1)$ noktasının solunda, doğruların arasında kalan ve $x + 2y > 3$, $x + y < 2$ olan $L$ bölgesini düşünelim. $L$ içinde $x' < 0$ ve $y' > 0$ olur. $0 < x < 1$ için $x + 2y = 3$ kenarında alan düşeydir ve $y' > 0$ olur. Yukarı gitmek $x + 2y$ değerini artırır, bu yüzden alan $L$'nin içine bakar. $0 < x < 1$ için $x + y = 2$ kenarında alan yataydır ve $x' = x(x - 1) < 0$ olur. Sola gitmek $x + y$ değerini azaltır, bu yüzden alan yine $L$'nin içine bakar. Bu nedenle $L$ içindeki bir yörünge $L$'den hiç çıkmaz: ilk çıkış anında alan içeri bakan bir kenarda bulunurdu ve bu andan hemen önce $L$'nin dışında olurdu. Yörünge sınırlıdır, bu yüzden @prop:phpl-monotone gereğince $L$'nin kapanışındaki bir denge noktasına yakınsar. Bunlar $(1, 1)$ ve $(0, 2)$ noktalarıdır. $x(t)$, $1$'in altındaki bir değerden kesin olarak azaldığı için limit $(0, 2)$'dir. Aynı biçimde $(1, 1)$'in sağındaki bölgedeki her yörünge $(3, 0)$ noktasına yakınsar.

Alt bölgedeki bir yörünge sağ üste doğru hareket eder. $L$ bölgesine ya da sağ bölgeye girer, ya da tüm $t \ge 0$ için alt bölgede kalır. Son durumda @prop:phpl-monotone gereğince bir denge noktasına yakınsar ve iki koordinat da arttığı için limit $(1, 1)$'dir. Üst bölgedeki bir yörünge sol alta doğru hareket eder ve aynı üç yoldan biriyle biter, ya da üst bölgenin içinden bir düğüme yakınsar. Demek ki açık kadrandaki her yörünge $(3, 0)$ noktasına, $(0, 2)$ noktasına ya da $(1, 1)$ eyerine yakınsar. $(1, 1)$ noktasına yakınsayan yörüngeler, eyere giren iki ayırıcı eğridir. Bunlar birlikte açık kadranı bölen bir eğri oluşturur: eğrinin üstünde $y$ türü kazanır ve $x$ türü yok olur, altında ise $x$ türü kazanır.
:::

::: figure fig:phpl-nullclines {fig=n4-phpl-nullclines width=1.0}
Rekabet eden türler için @eq:phpl-competition sisteminde $x'$ değerinin $x + 2y = 3$ sıfır eğimli eğrisi (kesikli) ve $y'$ değerinin $x + y = 2$ sıfır eğimli eğrisi (noktalı), dört bölgenin her birinde alanın yönünü gösteren oklarla. Gri yörüngeler $(3, 0)$ ve $(0, 2)$ düğümlerine gider. $(1, 1)$ eyerine giren ayırıcı eğriler (vurgu renginde) kadranı aralarında böler.
:::

Bu çözümlemede denge noktaları ve işaretlerin dışında hiçbir sayı kullanılmadı. Yörüngelerin ne kadar hızlı hareket ettiğini ya da ayırıcı eğrinin tam olarak nerede durduğunu söylemez. Ayırıcı eğriyi bir program bulur, @pit:phpl-grid-misses içindeki gibi.

::: check chk:phpl-nullclines
1. $x' = y - x^2$, $y' = x - 2$ için sıfır eğimli eğrileri ve kesişim noktasını bulun.
2. @ex:phpl-competition örneğinde, iki doğrunun da üstündeki bölgede alan hangi yöne bakar?
3. Bir çözüm $t \to \infty$ iken $(2, 5)$ noktasına yakınsıyor. $\mathbf{f}(2, 5)$ nedir?
:::
