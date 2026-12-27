---
title: Her alt küme için bir tahmin
source: content/F9-forcing/03-choice-gch-in-l/06-gchl-diamond.md
source_hash: "745e3eb4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Biri $\omega_1$'in bir $A$ alt kümesini aklından tutuyor ve onu bize aşağıdan başlayarak gösteriyor. $\alpha$ zamanında $A \cap \alpha$ kümesini görmüş oluyoruz. Her sayılabilir $\alpha$ için $A \cap \alpha$ hakkında bir tahmini önceden, hangi $A$'nın geleceğini bilmeden yazmamız gerekiyor. $2^{\aleph_1}$ tane $A$ kümesi ve yalnızca $\aleph_1$ tane tahmin var. Bir tahmin listesi, her $A$ için birçok yerde doğru olabilir mi?

Bu, fazla şey istemek gibi görünür. @sec:gchl-computing kısmının gösterdiği gibi, $\omega$'nın bir alt kümesi ve sonlu zamanlar için bu olanaksızdır. Ama $\omega_1$ üzerinde yerler limit ordinaller olabilir ve orada $\mathbf{L}$'nin hiç başarısız olmayan bir tahmin listesi vardır. R. B. Jensen bu listeyi Suslin problemi üzerine çalışmasında buldu [@jensen1972].

## Jensen ilkesi

$\omega_1$'de bir [[club-set|club]]'ın kapalı ve sınırsız bir alt küme olduğunu hatırlayın. Bir [[stationary-set|durağan küme]], $\omega_1$'in her club ile kesişen bir alt kümesidir (@def:club-stationary).

::: definition def:gchl-diamond (Elmas ilkesi)
Her $\alpha$ için $A_\alpha \subseteq \alpha$ olan bir $(A_\alpha : \alpha < \omega_1)$ dizisine, her $A \subseteq \omega_1$ için
$$ \{\alpha < \omega_1 : A \cap \alpha = A_\alpha\} $$ {#eq:gchl-guess}
kümesi durağan ise, bir **elmas dizisi** (diamond sequence) denir. Bir elmas dizisinin var olduğunu söyleyen $\Diamond$ ilkesine **elmas ilkesi** (diamond principle) denir.
:::

$A_\alpha$ kümesi, $\alpha$'daki *tahmin*dir. $A \cap \alpha = A_\alpha$ ise dizinin $A$'yı $\alpha$'da *yakaladığını* söyleriz. @fig:gchl-diamond bir $A$ kümesini ve üç tahmini gösteriyor.

::: figure fig:gchl-diamond {fig=f9-gchl-diamond width=0.95}
Bir $A \subseteq \omega_1$ kümesi (üstteki çizgi) ve üç yerdeki $A_\alpha$ tahminleri. $\alpha_1$ ve $\alpha_3$'te tahmin $A \cap \alpha$'ya eşittir, yani $A$ orada yakalanır. $\alpha_2$'de eşit değildir. $\Diamond$ ilkesi, her $A$ için, $A$'nın yakalandığı yerlerin her club ile kesiştiğini söyler.
:::

Neden bir club değil de durağan bir yerler kümesi istiyoruz? Bir liste iki kümeyi iki club üzerinde yakalayamaz. $A \ne B$ ise ve $\gamma$ bu kümelerin birinde olup öbüründe değilse, bütün $\alpha > \gamma$ için $A \cap \alpha \ne B \cap \alpha$ olur. Bu yüzden $A$'nın yakalandığı yerlerle $B$'nin yakalandığı yerlerin ortak elemanları yalnızca $\alpha \le \gamma$ ordinalleri olabilir. İki club ise her zaman $\gamma$'nın üstünde kesişir. Durağan kümelerde hepsine yer vardır.

::: example ex:gchl-even-guess (Çift ve tek ordinaller)
Her ordinal $\lambda + n$ biçimindedir; burada $\lambda = 0$ ya da $\lambda$ bir limittir ve $n \in \omega$'dır. $E \subseteq \omega_1$, $n$'si çift olanların kümesi, $O$ da $n$'si tek olanların kümesi olsun. $\omega_1$ üzerindeki club filtresi bir ultrafiltre değildir (@thm:club-ulam). Bu yüzden tümleyeni de durağan olan durağan bir $S$ kümesi vardır. Şöyle tanımlayalım:
$$ A_\alpha = \begin{cases} E \cap \alpha & \text{eğer } \alpha \in S, \\ O \cap \alpha & \text{eğer } \alpha \notin S . \end{cases} $$
Bu dizi $E$'yi her $\alpha \in S$'de, $O$'yu da her $\alpha \notin S$'de yakalar. Her iki yerler kümesi de durağandır. Dizi $\{0\} \cup O$ kümesini hiçbir $\alpha \ge 2$ yerinde yakalamaz. Dolayısıyla bir elmas dizisi değildir.

$\aleph_1$ tane ayrık durağan kümeyle, önceden verilmiş $\aleph_1$ tane kümeyi yakalayabiliriz. ZFC böyle durağan kümeler verir (F3, Kısım 9.7). $\Diamond$ ilkesi daha fazlasını vaat eder: $2^{\aleph_1}$ alt kümenin hepsini yakalar ve bunların hiçbiri önceden verilmiş değildir.
:::

## L'deki ispat

Bilmediğimiz kümeler için nasıl tahmin bulabiliriz? Fikir, *ilk karşı örneği* tahmin etmektir. Her $\alpha$ limitinde, o ana kadar yaptığımız bütün tahminlerden kaçan bir küme olup olmadığını sorarız. Varsa, $<_{\mathbf{L}}$ sıralamasında ilk olanını bir sonraki tahmin olarak alırız. Sonunda bir $A \subseteq \omega_1$ kümesi kaçarsa, böyle ilk $A$'yı alır ve ona sayılabilir bir alt modelde bakarız. Orada $A$ bir $\alpha$'da kesilir. Küçük dünya, $A \cap \alpha$'nın $\alpha$'nın altında kaçan ilk küme olduğunu söyler. Öyleyse $\alpha$'daki tahminimiz oydu ve $A$ kaçmaz.

İspatın birçok ayrıntısı vardır. İlk okumada onu atlayabilirsiniz. Bölümün geri kalanı için yukarıdaki fikir ve teoremin ifadesi yeterlidir.

::: theorem thm:gchl-diamond (Jensen)
$\mathbf{V} = \mathbf{L}$ ise $\Diamond$ geçerlidir.
:::

::: proof
Bir $\alpha \le \omega_1$ limit ordinali için bir $C \subseteq \alpha$ kümesi, $\alpha$'da sınırsızsa ve $\sup(C \cap \gamma) = \gamma$ olan her $\gamma < \alpha$ limit ordinalini içeriyorsa, ona $\alpha$'da bir club denir. $\alpha$ üzerinde tanımlı ve değerleri ikililer olan bir $s$ fonksiyonu için, bir $(A, C)$ ikilisinin şu özelliğini ele alalım:
$$ P(\alpha, s, A, C) : \quad A \subseteq \alpha, \ C \text{ şunda bir club: } \alpha, \text{ ve } A \cap \gamma \ne A_\gamma \text{ her eleman için: } \gamma \in C , $$ {#eq:gchl-escape}
burada $A_\gamma$, $s(\gamma)$'nın birinci bileşenidir. Bu özellik, $A$'nın $C$ club'ı üzerinde $s$'nin tahminlerinden kaçtığını söyler. İçindeki bütün niceleyiciler sınırlıdır, bu yüzden özellik geçişken kümeler için mutlaktır.

*Dizinin tanımı.* $\alpha < \omega_1$ için $s(\alpha) = (A_\alpha, C_\alpha)$'yı özyinelemeyle tanımlarız.

- $\alpha$ bir limit ordinal olsun. $P(\alpha, s \restriction \alpha, A, C)$ özelliğini sağlayan bir $(A, C)$ ikilisi varsa, $(A_\alpha, C_\alpha)$ bu ikililerin $<_{\mathbf{L}}$ sıralamasında ilki olsun. Yoksa $A_\alpha = C_\alpha = \emptyset$ olsun.
- $\alpha$, $0$ ya da bir ardıl ise $A_\alpha = C_\alpha = \emptyset$ olsun. Bu yerlerin hiçbir rolü olmayacak.

$(A_\alpha : \alpha < \omega_1)$ dizisinin bir elmas dizisi olduğunu iddia ediyoruz. Olmadığını varsayalım. O zaman en az bir $A \subseteq \omega_1$ için $A$'nın yakalandığı yerlerin kümesi durağan değildir, dolayısıyla bir $C$ club'ından ayrıktır. Bu, $P(\omega_1, s, A, C)$'nin geçerli olduğunu söyler. $(A, C)$, $<_{\mathbf{L}}$ sıralamasında bu özelliği taşıyan ilk ikili olsun.

*Her şey $L_{\omega_2}$'dedir.* @lem:gchl-subsets gereğince $A, C \in L_{\omega_2}$ olur. Sayılabilir bir $\alpha$ için, $\alpha$'nın alt kümelerinden oluşan her $(A', C')$ ikilisi $H(\omega_1) = L_{\omega_1}$ içindedir (@exr:cstr-h-omega-one). $L_{\omega_2}$ kümesi, kuvvet kümesi aksiyomu dışında ZF'yi ve $\sigma$'yı sağlar (@prop:cstr-l-kappa). Bu yüzden $s$ için özyinelemeyi $L_{\omega_2}$'nin içinde yapabiliriz. Her adımda $L_{\omega_2}$, $\mathbf{V}$ ile aynı ikilileri görür, $P$ özelliği hakkında doğru karar verir ve @prop:gchl-order-absolute gereğince ikilileri doğru karşılaştırır. Böylece özyineleme aynı fonksiyonu verir ve $s \in L_{\omega_2}$ olur.

*Tanımlanabilirlik.* $\omega_1$ ordinali $L_{\omega_2}$'de parametresiz tanımlanabilir (@ex:gchl-collapse-omega-two). Bu yüzden $s$ fonksiyonu orada özyinelemesiyle tanımlanabilir. $(A, C)$ ikilisi $P(\omega_1, s, A, C)$ özelliğini taşıyan ilk ikilidir ve $L_{\omega_2}$, $<_{\mathbf{L}}$'nin bir başlangıç dilimidir. Bu yüzden bu ikili de $L_{\omega_2}$'de tanımlanabilir.

*Sayılabilir bir alt model.* $X \preccurlyeq L_{\omega_2}$ sayılabilir olsun (@thm:lsk-downward). O zaman $\omega_1$, $s$, $A$ ve $C$, tanımlanabildikleri için $X$'tedir. @ex:gchl-collapse-omega-two gereğince $\alpha = X \cap \omega_1$ sayılabilir bir limit ordinaldir, çöküş $\pi : X \to L_\beta$ dönüşümüdür ve şunlar geçerlidir:
$$ \pi(\omega_1) = \alpha, \qquad \pi(A) = A \cap \alpha, \qquad \pi(C) = C \cap \alpha . $$

*$s$'nin görüntüsü.* $s$'nin elemanları, $\gamma < \omega_1$ olmak üzere $(\gamma, s(\gamma))$ ikilileridir. Böyle bir ikili ancak ve ancak $\gamma \in X$ ise $X$'tedir, bu da $\gamma < \alpha$ demektir. $\gamma < \alpha$ için $s(\gamma) = (A_\gamma, C_\gamma)$ kümesi $X$'tedir, $A_\gamma$ ve $C_\gamma$ da $\gamma \subseteq X$'in alt kümeleridir. Bu yüzden $\pi$, $A_\gamma$ ve $C_\gamma$'yı yerinden oynatmaz, $s(\gamma)$ ve $(\gamma, s(\gamma))$'yı da yerinden oynatmaz. Dolayısıyla $\pi(s) = \{(\gamma, s(\gamma)) : \gamma < \alpha\} = s \restriction \alpha$ olur.

*$L_\beta$ ne söyler?* $L_{\omega_2}$, “$(A, C)$, $P(\omega_1, s, A, C)$ özelliğini taşıyan ilk ikilidir” cümlesini sağlar. $\pi$ dönüşümü, elemanter bir alt modelden başlayan bir izomorfizmadır. Bu yüzden $L_\beta$ şunu sağlar:
$$ (A \cap \alpha, C \cap \alpha) \text{ şu özelliği taşıyan ilk ikilidir: } P(\alpha, s \restriction \alpha, A \cap \alpha, C \cap \alpha) . $$
Bu, $\mathbf{V}$'de de doğru mudur? $P$ özelliği mutlaktır. @thm:gchl-condensation gereğince $\sigma$ cümlesi $L_\beta$'da doğrudur, bu yüzden $L_\beta$ doğru $<_{\mathbf{L}}$ sıralamasına sahiptir ve bir başlangıç dilimidir. $P$ özelliğini taşıyan daha küçük bir ikili $L_\beta$'da olurdu ve $L_\beta$ onu görürdü. Demek ki önerme $\mathbf{V}$'de doğrudur.

*Son.* $\alpha$ ordinali bir limit ordinaldir. Bu yüzden dizinin tanımı gereğince $(A_\alpha, C_\alpha) = (A \cap \alpha, C \cap \alpha)$ olur. Özel olarak $A \cap \alpha = A_\alpha$'dır. Ama $C \cap \alpha$, $\alpha$'da bir club'dır, bu yüzden $C$, $\alpha$'da sınırsızdır ve $C$ kapalı olduğu için $\alpha \in C$ olur. $C$'nin seçimi gereğince $A \cap \alpha \ne A_\alpha$'dır. Bu bir çelişkidir.
:::

Sıralamanın iki kullanımı farklı büyüklüklerdedir. Özyinelemede, sayılabilir bir $\alpha$ için ilk ikiliyi seçeriz. Çelişkiyle ispatta ise $\omega_1$ için ilk ikiliyi seçeriz. Yoğunlaşma lemması bu iki seçimi karşılaştırır. Bu, keyfî bir seçim fonksiyonuyla işe yaramazdı.

## Tahminlerden süreklilik hipotezine

::: proposition prop:gchl-diamond-ch (Elmas ilkesi CH'yi gerektirir)
$\Diamond$ geçerliyse $2^{\aleph_0} = \aleph_1$ olur.
:::

::: proof
$(A_\alpha : \alpha < \omega_1)$ bir elmas dizisi ve $x \subseteq \omega$ olsun. O zaman $x$, $\omega_1$'in de bir alt kümesidir. $\{\alpha < \omega_1 : \alpha \ge \omega\}$ kümesi bir club'dır, bu yüzden $x \cap \alpha = A_\alpha$ olan bir $\alpha \ge \omega$ vardır. $x \subseteq \omega \subseteq \alpha$ olduğundan bu, $x = A_\alpha$ demektir. Böylece her gerçek sayı $(A_\alpha : \alpha < \omega_1)$ listesindedir ve en çok $\aleph_1$ tane gerçek sayı vardır. Cantor teoremi gereğince en az $\aleph_1$ tane vardır.
:::

İspat, ilkeyi yalnızca sınırlı $A$ kümeleri için kullanır. Sınırsız bir $A$ için tahminler daha fazlasını söyler: $\omega_1$'in bütün alt kümeleri hakkında sayılabilir yerlerde bir şey söylerler. $\Diamond$'ın $\omega_1$ adımlı inşalarda bu kadar yararlı olmasının nedeni budur. Böyle bir inşa $2^{\aleph_1}$ olası engelle baş etmek zorundadır ve yalnızca $\aleph_1$ adımı vardır. $\Diamond$ ile, $\alpha$ adımında tahmin edilen bir engelle baş eder. Bir sonraki kısım bunu Suslin problemi için yapar.

::: example ex:gchl-implications (Bir gerektirmeler zinciri)
ZFC'de şunu ispatladık:
$$ \mathbf{V} = \mathbf{L} \ \Longrightarrow \ \Diamond \ \Longrightarrow \ 2^{\aleph_0} = \aleph_1 \ \Longrightarrow \ 2^{\aleph_0} < 2^{\aleph_1} . $$
Birinci ok @thm:gchl-diamond, ikincisi @prop:gchl-diamond-ch ile verilir. Üçüncüsü için, Cantor teoremi gereğince $2^{\aleph_0} = \aleph_1 < 2^{\aleph_1}$ olur.

ZFC tutarlıysa, okların hiçbiri ZFC'de tersine çevrilemez. Birinci ve üçüncü ok için zorlama modeller verir: biri $\Diamond$'ın geçerli olduğu ve yeni bir gerçek sayı içeren bir model, biri de $2^{\aleph_0} = \aleph_2$ ve $2^{\aleph_1} = \aleph_3$ olan bir model (Bölüm 6-8). İkinci ok için Jensen, CH'nin geçerli ama $\Diamond$'ın yanlış olduğu bir model buldu [@devlinjohnsbraten1974]. Bunu ispatlamıyoruz.
:::

@fig:gchl-implications zinciri iki sonuç daha ekleyerek çiziyor.

::: figure fig:gchl-implications {fig=f9-gchl-implications width=0.95}
Bu bölümde $\mathbf{V} = \mathbf{L}$'den çıkan sonuçlar. Her ok, ZFC'nin ispatladığı bir gerektirmedir ve ispatının yeriyle birlikte verilmiştir. En zayıf önermeler sağdadır. GCH ve $\Diamond$'ın her ikisi de CH'yi verir, $\Diamond$ ayrıca bir Suslin ağacı verir.
:::

::: check chk:gchl-diamond
1. $(A_\alpha)$ bir elmas dizisi olsun. Tahminlerin sonlu tanesini değiştirin. Dizi hâlâ bir elmas dizisi midir? Ya bütün ardıl ordinallerdeki tahminleri değiştirirsek?
2. @thm:gchl-diamond için verilen ispattaki özyineleme, ikinci bileşenler olan $C_\alpha$'ları neden yanında taşır?
3. Bir dizi her $A \subseteq \omega_1$ kümesini bir $\alpha \ge \omega$ yerinde en az bir kez yakalıyor. Bundan CH çıkar mı?
4. @thm:gchl-diamond için verilen ispat, $\alpha$'nın bir limit ordinal olduğunu nerede kullanır?
:::
