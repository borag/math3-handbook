---
title: Temsil edilebilir funktörler
source: content/F6-category-theory/07-adjoint-functor-theorems/07-aft-representable.md
source_hash: "91e20ddd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $H \colon \mathcal{C} \to \mathsf{Set}$ funktörü, bir $A$ nesnesi için $H \cong \mathcal{C}(A, -)$ ise temsil edilebilirdir (@def:yon-representable). Bölüm 4, bunun ancak ve ancak $\operatorname{el}(H)$ elemanlar kategorisinin bir başlangıç nesnesi varsa gerçekleştiğini gösterdi (@thm:yon-elements). @thm:aft-initial ile birlikte bu, temsil edilebilirlik için @thm:aft-general ile aynı biçimde bir test verir.

::: theorem thm:aft-representable (Temsil edilebilirlik teoremi) {lean="none: this library has only one direction, not the converse that gives a representable functor"}
$\mathcal{C}$ tam bir kategori olsun ve $H \colon \mathcal{C} \to \mathsf{Set}$ bir funktör olsun. O zaman $H$, ancak ve ancak limitleri koruyorsa ve $x_i \in H(A_i)$ olmak üzere $(A_i, x_i)$, $i \in I$, ikililerinden oluşan ve aşağıdaki özelliği olan bir küme varsa temsil edilebilirdir. Özellik şudur: her $Y$ nesnesi ve her $y \in H(Y)$ için, $H(h)(x_i) = y$ olacak biçimde $i \in I$ ve $h \colon A_i \to Y$ vardır.
:::

::: proof
$H \cong \mathcal{C}(A, -)$ ise $H$, @thm:lim-hom-preserves gereğince limitleri korur. Bir $x \in H(A)$ evrensel elemanı, @def:yon-universal-element gereğince istenen özelliğe sahip olan $\{(A, x)\}$ kümesini verir.

Tersine, $\mathbf{1} = \{\ast\}$ olsun. Bir $y \in H(Y)$ elemanı bir $\mathbf{1} \to H(Y)$ fonksiyonudur, bu yüzden $\operatorname{el}(H)$ kategorisi $(\mathbf{1} \downarrow H)$ virgül kategorisidir. $H$ limitleri koruduğu için bu kategori, @lem:aft-comma-complete gereğince tamdır. $(A_i, x_i)$ ikilileri onun bir zayıf başlangıç kümesini oluşturur. @thm:aft-initial gereğince $\operatorname{el}(H)$ kategorisinin bir başlangıç nesnesi vardır ve @thm:yon-elements gereğince bu, $H$'nin bir evrensel elemanıdır. Böylece $H$ temsil edilebilirdir.
:::

Teorem, çözüm kümesini tek bir $\mathbf{1}$ nesnesinde kullanır. @thm:aft-general ise her $X$ kümesinde bir çözüm kümesi isterdi. Dört örnek verelim. İlk üçünde temsil eden nesne elle kurulabilir, ama teorem onun varlığını bu inşa olmadan ispatlar. Dördüncü funktör temsil edilebilir değildir.

1. $H \colon \mathsf{Grp} \to \mathsf{Set}$, $G$ grubunu, $a^2 = b^3$ olan $(a, b) \in G \times G$ ikililerinin kümesine götürsün. Grupların çarpımları ve eşitleyicileri alttaki kümeler üzerinde hesaplanır (@prop:lim-grp-creates). $a^2 = b^3$ bağıntısı bir çarpımda ya da bir alt grupta, ancak ve ancak her çarpanda ya da bütün grupta sağlanıyorsa sağlanır. Bu yüzden $H$ çarpımları ve eşitleyicileri, dolayısıyla bütün limitleri korur. $G$ içindeki bir $(a, b)$ ikilisi, @prop:aft-size-bound gereğince $\langle a, b \rangle$ sayılabilir alt grubunda yer alır. Bu yüzden $K$, $\mathbb{N}$'nin bir alt kümesi üzerinde bir grup olmak üzere $(K, (a, b))$ ikilileri teoremin istediği kümeyi verir. Temsil eden nesne, üreteçler ve bağıntılarla verilen $\langle a, b \mid a^2 = b^3 \rangle$ grubudur (A3, Bölüm 11).
2. $H \colon \mathsf{CRing} \to \mathsf{Set}$, değişmeli bir halkayı onun $R^{\times}$ tersinir elemanlar kümesine götürsün. Bir çarpımın tersinir elemanı, tersinir elemanlardan oluşan bir ailedir. $u$, $R$'nin tersinir elemanıysa ve $f, g \colon R \to R'$ eşitleyicisinde yer alıyorsa $u^{-1}$ de oradadır, çünkü $f(u^{-1}) = f(u)^{-1} = g(u)^{-1} = g(u^{-1})$. Bu yüzden $H$ limitleri korur. Bir $u$ tersinir elemanı, $u$ ve $u^{-1}$ ile üretilen sayılabilir alt halkada yer alır. Teorem bir temsil eden nesne verir ve @prop:yon-ring-units bunun $\mathbb{Z}[x, x^{-1}]$ olduğunu gösterir.
3. $R$ değişmeli bir halka, $M$ ve $N$ de $R$-modülleri olsun. $H \colon \mathsf{Mod}_R \to \mathsf{Set}$, $L$ modülünü $M \times N \to L$ [[bilinear-map|çift doğrusal dönüşümlerinin]] kümesine götürsün. $H$ limitleri korur, çünkü çift doğrusallık bir çarpımın her koordinatında ve bir alt modül için bütün modülde kontrol edilir. Bir $b$ çift doğrusal dönüşümü değerlerini, $b(M \times N)$ ile üretilen alt modülde alır ve bu alt modülün en çok $\max(|M \times N|, |R|, \aleph_0)$ elemanı vardır. Temsil eden nesne, $(m, n) \mapsto m \otimes n$ evrensel çift doğrusal dönüşümüyle birlikte $M \otimes_R N$ [[tensor-product|tensör çarpımıdır]].
4. $H \colon \mathsf{CBA} \to \mathsf{Set}$, $B$ cebirini $B$ içindeki dizilerin $B^{\mathbb{N}}$ kümesine götürsün. $H$, unutkan funktörün kopyalarının bir çarpımıdır, bu yüzden limitleri korur. Temsil edilebilir değildir: temsil eden bir nesne, $\mathbb{N}$ üzerinde serbest bir tam Boole cebiri olurdu ve @sec:aft-question gereğince böyle bir cebir yoktur. Bu yüzden teorem gereğince, istenen özelliğe sahip bir ikililer kümesi yoktur.

Cebirsel topolojide Brown'un temsil edilebilirlik teoremi, noktalı bağlantılı CW komplekslerinin homotopi kategorisi üzerindeki bir kontravaryant funktörün ne zaman temsil edilebilir olduğuna karar verir. Homotopi kategorisinin limitleri azdır ve uzayların kama toplamları ile Mayer-Vietoris kareleri üzerindeki iki daha zayıf koşul, @thm:aft-representable içindeki limitlerin yerini alır.

::: check chk:aft-representable
1. $G$ grubunu, $a^2 = 1$ olan $a$ elemanlarının kümesine götüren $\mathsf{Grp} \to \mathsf{Set}$ funktörünü hangi grup temsil eder?
2. $X$ kümesini $X \times X$ kümesine götüren $\mathsf{Set} \to \mathsf{Set}$ funktörü limitleri korur mu? Onu hangi küme temsil eder?
3. $G$ grubunu, mertebesi tam olarak $2$ olan elemanlarının kümesine götüren $\mathsf{Grp} \to \mathsf{Set}$ funktörü limitleri neden korumaz?
:::
