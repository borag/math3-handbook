---
title: Easton lemması
source: content/F9-forcing/08-easton/04-east-lemma.md
source_hash: "55953309"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısmi sıralı kümelerin iki özelliği kardinallerimizi korudu. Bir zincir koşulu büyük kardinalleri korur, kapalılık ise küçük olanları korur. Bir $\mathbb{P} \times \mathbb{Q}$ çarpımında bir çarpan birinci özelliği, diğer çarpan ikinci özelliği taşıyabilir. Bunlardan biriyle zorlama yaparız. Diğeri özelliğini yeni modelde korur mu? @fig:east-lemma cevabı gösteriyor.

Kapalılık için cevabın hayır olabileceğini gördük. Bir önceki kısımdaki $\mathbb{P}_1$ kısmi sıralı kümesi $M$'de $\omega_1$-kapalıdır, $M[G]$'de ise değildir. Ama kapalılıktan bize gereken yalnızca onun sonucudur: yeni kısa fonksiyonlar ortaya çıkmaz. Bu sonuç ayakta kalır. Easton bu lemmayı kendi teoremi için ispatladı [@easton1970]. $M$'nin sonsuz bir $\lambda$ kardinalini sabit tutalım ve $M$'deki bir sonraki kardinal için $\lambda^+$ yazalım. @def:pcar-closed içindeki kapalılık indisini hatırlayın: $\lambda^+$-kapalı bir kısmi sıralı kümede uzunluğu en çok $\lambda$ olan her azalan dizinin bir alt sınırı vardır.

::: lemma lem:east-easton (Easton lemması)
$\lambda$, $M$'nin sonsuz bir kardinali olsun. $\mathbb{P}, \mathbb{Q} \in M$ zorlama kısmi sıralı kümeleri şöyle olsun: $M$'de $\mathbb{P}$ kısmi sıralı kümesi $\lambda^+$-zincir koşulunu sağlar ve $\mathbb{Q}$, $\lambda^+$-kapalıdır. $G \times H$, $\mathbb{P} \times \mathbb{Q}$ için $M$ üzerinde jenerik olsun.

1. $\mathbb{P}$, $\lambda^+$-zincir koşulunu $M[H]$'de sağlar.
2. $\lambda$'dan ordinallere giden ve $M[G][H]$'de olan her fonksiyon $M[G]$'dedir. Özel olarak $\lambda$'nın $M[G][H]$'deki ve $M[G]$'deki alt kümeleri aynıdır.
:::

::: figure fig:east-lemma {fig=f9-east-lemma width=0.9}
Her çarpanın diğerinden sonra koruduğu şey. $M$'den $M[H]$'ye geçerken $\mathbb{Q}$ kısmi sıralı kümesi $\lambda^+$-kapalıdır ve $\mathbb{P}$ zincir koşulunu korur. $M$'den $M[G]$'ye geçerken $\mathbb{P}$ kısmi sıralı kümesi $\lambda^+$-cc özelliğini taşır. Ondan sonra $\mathbb{Q}$ kapalılığını yitirebilir, ama $\lambda$ üzerinde yeni bir fonksiyon eklemez.
:::

Madde 2'nin ispatı bu bölümün en zor ispatıdır. İlk okumada onu atlayabilirsiniz, çünkü daha sonra yalnızca ifadeyi kullanırız.

::: proof
*Madde 1.* $M$'nin $\lambda^+$ ordinali, @thm:pcar-closed gereğince $M[H]$'de hâlâ bir kardinaldir. $M[H]$'de $\mathbb{P}$'nin bu büyüklükte bir antizinciri olduğunu varsayalım. O zaman $M[H]$'de, değerleri ikişer ikişer bağdaşmayan birebir bir $a : \lambda^+ \to \mathbb{P}$ fonksiyonu vardır. $\dot a$, $a$ için bir ad olsun. Bir $q_0 \in H$, $\dot a$'nın böyle bir fonksiyon olduğunu zorlar.

$M$'de çalışırız ve $q_0$'ın altında azalan bir $(q_\xi)_{\xi < \lambda^+}$ dizisi ile $a_\xi \in \mathbb{P}$ koşullarını şu sağlanacak biçimde kurarız:
$$ q_\xi \Vdash \dot a(\check \xi) = \check a_\xi . $$
$\xi$ adımında, uzunluğu $\lambda^+$'dan küçük olan azalan bir $(q_\eta)_{\eta < \xi}$ dizimiz vardır. Bu dizinin bir alt sınırı vardır, çünkü $\mathbb{Q}$, $\lambda^+$-kapalıdır. ($\xi = 0$ için sınır olarak yukarıdaki $q_0$ koşulunu kullanırız. Yeni koşul onun yerine geçer ve bundan sonra $q_0$ adını taşır.) @lem:fnam-decide gereğince bu sınırın altında $\dot a(\check \xi)$'nin değerini belirleyen bir koşul vardır. Bu koşulu $q_\xi$, değeri de $a_\xi$ olarak alırız. Özyineleme $M$'dedir, çünkü zorlama $M$'de tanımlanabilirdir ve $M$ seçim aksiyomunu sağlar.

$\eta < \xi < \lambda^+$ olsun. O zaman $q_\xi$, $\dot a(\check \eta) = \check a_\eta$ ve $\dot a(\check \xi) = \check a_\xi$ eşitliklerini zorlar; bu iki değerin $\mathbb{P}$'de bağdaşmadığını da zorlar. $\mathbb{P}$'nin iki koşulu bir jenerik genişlemede ancak ve ancak $M$'de bağdaşıyorlarsa bağdaşır. Demek ki $a_\eta$ ve $a_\xi$, $M$'de bağdaşmaz. $a_\xi$ koşulları $M$'de $\lambda^+$ büyüklüğünde bir antizincir oluşturur; bu bir çelişkidir.

*Madde 2.* $f \in M[G][H]$, $\lambda$'dan ordinallere giden bir fonksiyon olsun. Görüntü kümesi bir kümedir, bu yüzden bir $\theta$ ordinali için $f : \lambda \to \theta$ olur. $\dot f$, $\mathbb{P} \times \mathbb{Q}$'ya göre $f$ için bir ad olsun. Bir $(p_0, q_0) \in G \times H$, $\dot f$'nin $\check \lambda$'dan $\check \theta$'ya bir fonksiyon olduğunu zorlar. Öyle bir $q \in H$ koşulu arıyoruz ki $q$'dan sonra $\dot f$'nin bütün değerlerini $G$ filtresi belirlesin.

*Ne istiyoruz.* $D$, $M$'de her $\xi < \lambda$ için aşağıdaki özellikleri taşıyan $(A_\xi)_{\xi < \lambda}$ ve $(h_\xi)_{\xi < \lambda}$ dizilerinin var olduğu bütün $q \in \mathbb{Q}$ koşullarının kümesi olsun.

- $A_\xi$, $\mathbb{P}$'de $p \le p_0$ koşullarından oluşan bir antizincirdir ve maksimaldir: her $r \le p_0$, $A_\xi$'nin bir elemanıyla bağdaşır.
- $h_\xi$, $A_\xi$'den $\theta$'ya bir fonksiyondur. $p \in A_\xi$ ve $\alpha = h_\xi(p)$ ise $(p, q) \Vdash \dot f(\check \xi) = \check \alpha$ olur.

$D$ kümesi @thm:fnam-definability gereğince $M$'dedir. $D$'nin $q_0$'ın altında yoğun olduğunu gösterelim.

*Bir değer.* $\xi < \lambda$ ve $q_1 \le q_0$ olsun. Bir $q^* \le q_1$ ve $q^*$ için bu iki özelliği taşıyan bir $(A_\xi, h_\xi)$ ikilisi buluruz. $M$'de $\zeta$ üzerinde özyinelemeyle $p_\zeta \in \mathbb{P}$ ve $r_\zeta \in \mathbb{Q}$ koşullarını ve $\alpha_\zeta < \theta$ ordinallerini seçeriz. $\zeta < \lambda^+$ olmak üzere, bunların bütün $\eta < \zeta$ için seçildiğini varsayalım. $p_\eta \le p_0$ koşulları ikişer ikişer bağdaşmaz ve $(r_\eta)_{\eta < \zeta}$ dizisi $q_1$'in altında azalandır. İki durum vardır.

- Bir $p \le p_0$, bütün $\eta < \zeta$ için $p_\eta$ ile bağdaşmaz. Kapalılık gereğince $r_\eta$ koşullarının bir $r \le q_1$ alt sınırı vardır. $(p, r)$'yi, $\dot f(\check \xi)$'yi belirleyen bir $(p_\zeta, r_\zeta)$ koşuluna genişletiriz ve $\alpha_\zeta$ bu değer olsun deriz. O zaman $p_\zeta$, daha önceki bütün $p_\eta$ koşullarıyla bağdaşmaz.
- Böyle bir $p$ yoktur. O zaman özyineleme $\zeta$'da durur.

Özyineleme bir $\zeta < \lambda^+$ değerinde durur. Durmasaydı $\{p_\zeta : \zeta < \lambda^+\}$, zincir koşuluna aykırı olarak, $\mathbb{P}$'de $\lambda^+$ büyüklüğünde bir antizincir olurdu. $\zeta$ özyinelemenin durduğu aşama olsun, $A_\xi = \{p_\eta : \eta < \zeta\}$ olsun ve $h_\xi(p_\eta) = \alpha_\eta$ olsun. $A_\xi$ antizinciri $p_0$'ın altında maksimaldir, çünkü ikinci durum geçerlidir. $(r_\eta)_{\eta < \zeta}$ dizisinin uzunluğu $\lambda^+$'dan küçüktür. Bu yüzden bir $q^* \le q_1$ alt sınırı vardır. Her $\eta < \zeta$ için $(p_\eta, q^*) \le (p_\eta, r_\eta)$ olur. Dolayısıyla $(p_\eta, q^*)$, $\dot f(\check \xi) = \check \alpha_\eta$ eşitliğini zorlar.

*Bütün değerler.* $q_1 \le q_0$ olsun. $M$'de $q_1$'in altında azalan bir $(s_\xi)_{\xi < \lambda}$ dizisi kurarız. $\xi$ adımında, $\eta < \xi$ olan $s_\eta$ koşullarının bir alt sınırını alırız. Bir önceki paragraf, bu sınırın altında bir $s_\xi$ koşulunu bir $(A_\xi, h_\xi)$ ikilisiyle birlikte verir. Sonunda dizinin uzunluğu $\lambda$ olur ve kapalılık gereğince dizinin bir $q$ alt sınırı vardır. Daha küçük koşullar daha fazlasını zorlar, bu yüzden $q$ ve $(A_\xi, h_\xi)$ ikilileri $q \in D$ olduğunu gösterir. Demek ki $D$, $q_0$'ın altında yoğundur.

*$M[G]$'deki fonksiyon.* $H$ jenerik ve $q_0 \in H$ olduğundan bir $q \in H \cap D$ vardır. $q$'nun $M$'deki $(A_\xi)$ ve $(h_\xi)$ dizilerini sabit tutalım. $p_0 \in G$ olduğundan $G$ filtresi her $A_\xi$ ile tek bir $p$ elemanında kesişir; bu, @lem:fpos-maximal-antichain ve @prop:fpos-dense-below gereğincedir. O zaman $(p, q) \in G \times H$ ve dolayısıyla $f(\xi) = h_\xi(p)$ olur. Bu, $f$'yi $G$'den ve $M$'nin iki dizisinden betimler. Demek ki $f \in M[G]$. $\lambda$'nın bir alt kümesi karakteristik fonksiyonuyla verilir ve son iddia bundan çıkar.
:::

İki varsayımı nerede kullandık? “Bir değer” adımında kapalılık, uzunluğunu başta bilmediğimiz bir dizi boyunca işler. Zincir koşulu, bu uzunluğun $\lambda^+$'dan küçük olduğunu güvence altına alır. “Bütün değerler” adımında kapalılık, uzunluğu $\lambda$ olan bir dizi boyunca işler. $\lambda$'nın düzenli olmasına hiçbir yerde ihtiyaç duymadık. Bu yüzden lemma, $\lambda = \aleph_\omega$ ve kısmi sıralı kümelerin $\aleph_{\omega + 1}$ ile ifade edilen özellikleri için de doğrudur.

## İki kardinale dönüş

$\lambda = \aleph_0$ ile @prop:east-order içindeki $\mathbb{P}_0$ ve $\mathbb{P}_1$ kısmi sıralı kümelerini alın. Birincisi ccc özelliğini taşır; bu, $\aleph_1$-zincir koşuludur. İkincisi $M$'de $\omega_1$-kapalıdır. Lemmanın 2. maddesi, $M[G \times H]$'nin bütün gerçek sayılarının $M[G]$'de olduğunu söyler. Demek ki $\mathbb{P}_1$, $M[G]$'ye hiçbir gerçek sayı eklemez. Ayrıca $2^{\aleph_0} = \aleph_3$ eşitliğini, $M[G]$ için @thm:east-one sonucundan, ikinci bir sayım yapmadan elde ederiz. Daha büyük kardinaller için de istediğimiz, bu iş bölümüdür.

::: example ex:east-lemma-needs (Zincir koşulu gereklidir)
$\lambda = \aleph_0$, $\mathbb{P} = \operatorname{Fn}(\omega, \omega_1)^M$ ve $\mathbb{Q} = \operatorname{Fn}(\omega_1, 2, \omega_1)^M$ olsun. O zaman $\mathbb{Q}$, $M$'de $\omega_1$-kapalıdır. Ama $\mathbb{P}$'nin $\aleph_1$ büyüklüğünde bir antizinciri vardır: $\alpha < \omega_1$ için $\{(0, \alpha)\}$ koşulları. Madde 2'nin geçerli olmadığını gösterelim.

$M[G]$'de $\omega_1^M$ ordinali sayılabilirdir. Bu yüzden $M[G]$'de, en küçük üst sınırı $\omega_1^M$ olan $\gamma_0 < \gamma_1 < \dots$ ordinalleri vardır. $g : \omega_1^M \to 2$, $H$'nin birleşimi olsun ve $y(n) = g(\gamma_n)$ olsun. $y \notin M[G]$ olduğunu iddia ediyoruz. $x \in 2^\omega \cap M[G]$ olsun. Bir $q \in \mathbb{Q}$ koşulu $M$'de sayılabilirdir, bu yüzden tanım kümesi $\omega_1^M$'de sınırlıdır ve bir $\gamma_n$ bu sınırın üstündedir. $q$'yu $\gamma_n$'de $1 - x(n)$ değeriyle genişletiriz. Demek ki $y \ne x$ olmasını zorlayan koşullar yoğundur. Bu yoğun küme $M[G]$'dedir ve $H$, $M[G]$ üzerinde jeneriktir. Dolayısıyla $y \ne x$ olur. Demek ki $\mathbb{Q}$, $M$'ye hiçbir gerçek sayı eklemediği hâlde $M[G]$'ye yeni bir gerçek sayı ekler.
:::

::: check chk:east-lemma
1. Madde 2'nin ispatının hangi adımı @ex:east-lemma-needs içinde geçerli olmaz?
2. $M$'de $\mathbb{P}$ ccc özelliğini taşısın ve $\mathbb{Q}$, $\sigma$-kapalı olsun. $\omega_1^M$, $M[G \times H]$'de bir kardinal midir?
3. $M[G][H]$'de, $\lambda^+$'dan $2$'ye giden ve $M[G]$'de olmayan yeni fonksiyonlar bulunabilir mi? @prop:east-order içindeki kısmi sıralı kümelerle bir örnek verin.
4. Madde 1'de özyinelemenin $\lambda^+$ adımı vardır ve $\mathbb{Q}$'da bu uzunluktaki dizilerin alt sınırlarının bulunması gerekmez. Bu neden bir sorun değildir?
:::
