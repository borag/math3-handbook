---
title: "Hücreler zincir verir"
source: content/G5-algebraic-topology/08-cellular-homology/01-cell-examples.md
source_hash: "8c1e1fdd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 6'nın tekil zincirleri her uzay için tanımlıdır ve güçleri buradan gelir. Hesap için kullanışsız olmalarının nedeni de budur. $C_2(S^2)$ grubu, bütün sürekli $\Delta^2 \to S^2$ dönüşümleri üzerinde serbesttir; bu, $\mathbb{R}$'den daha çok elemanı olan bir kümedir. Bölüm 7'nin homotopi değişmezliği, eksizyonu ve uzun tam dizileri, tek bir tekil çevrim bile yazmadan $H_n(S^n)$'yi hesaplar. Ama verilen bir uzayın homolojisinin okunabileceği sonlu bir sayı listesini henüz vermezler.

Simpleksel homoloji böyle bir liste verir. @fig:cell-opening içindeki yirmiyüzlü, merkezinden yapılan radyal izdüşümle, uzayı $S^2$'ye homeomorf olan bir simpleksel komplekstir. Zincir grupları $\mathbb{Z}^{12}$, $\mathbb{Z}^{30}$ ve $\mathbb{Z}^{20}$'dir ve sınır matrislerinin boyutları $12 \times 30$ ve $30 \times 20$'dir. @thm:shom-snf-homology ve @thm:shom-simplicial-singular gereğince bu iki matrisin Smith normal biçimleri $H_0 \cong \mathbb{Z}$, $H_1 = 0$ ve $H_2 \cong \mathbb{Z}$ verir. Bölüm 6'nın programı bunu bir anda yapar, ama elle bu uzun bir hesaptır.

@fig:cell-opening içindeki ikinci resimde bir $v$ $0$-hücresi ve bir $2$-hücre vardır. Bir CW kompleksinin zincirlerinin, hesaplayabildiğimiz bir sınırla, hücreleri üzerinde serbest olduğunu varsayalım. Burada gruplar $0$ ve $2$ derecelerinde $\mathbb{Z}$, $1$ derecesinde $0$ olurdu. Her sınır dönüşümü $0$ grubundan başlar ya da orada biterdi, dolayısıyla $0$ olurdu ve homoloji hiç uğraşmadan $\mathbb{Z}$, $0$, $\mathbb{Z}$ olurdu. Bu bölüm bunun doğru olduğunu gösterir. $k$ derecesindeki hücresel zincir grubu $k$-hücreler üzerinde serbesttir ve hücresel zincir kompleksinin homolojisi, uzayın tekil homolojisidir.

Bir hücrenin sınırı özen ister. $0$, $1$ ve $2$ boyutlarının her birinde bir hücresi olan projektif düzlemi alın (@prop:cw-projective). $1$-iskeleti, $v$ noktasından geçen bir $a$ çemberidir ve $2$-hücrenin sınırı, $a a$ kelimesinin söylediği gibi, $a$'nın çevresinde aynı yönde iki kez dolanır. $2$-hücrenin hücresel sınırı $2 a$'dır ve $a$'nın sınırı $v - v = 0$'dır. Demek ki kompleks şudur:
$$ 0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \to 0 , $$
ve homolojisi $0$ derecesinde $\mathbb{Z}$, $1$ derecesinde $\mathbb{Z}/2$ ve $2$ derecesinde $0$'dır. Bunlar, @prop:shom-rp2 önermesinde iki üçgenden bulunan gruplardır.

Simidin bir $v$ köşesi, $a$ ve $b$ olmak üzere iki ayrıtı ve $a b a^{-1} b^{-1}$ kelimesi boyunca yapıştırılmış bir $2$-hücresi vardır. $2$-hücrenin sınırı $a$'nın üzerinden bir kez ileri, bir kez geri geçer, dolayısıyla $a$'nın katsayısı $1 - 1 = 0$'dır ve aynısı $b$ için de geçerlidir. Bütün sınırlar $0$'dır ve homoloji, Bölüm 6'nın $7$, $21$ ve $14$ simpleksli, $7$ köşeli simidindeki gibi, $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$'dir. Klein şişesinin kelimesi $a b a b^{-1}$'dir. $a$ harfi iki kez ileri yönde, $b$ ise her yönde bir kez geçer, dolayısıyla $2$-hücrenin sınırı $2 a$'dır ve $H_1 \cong \mathbb{Z} \oplus \mathbb{Z}/2$'dir.

Bu örneklerde bir ayrıtın, bir $2$-hücrenin sınırındaki katsayısı, yapıştırma ilmeğinin ayrıtın üzerinden kaç kez geçtiğini, yönler için işaretlerle, sayar. Bir $S^{k-1} \to X^{k-1}$ dönüşümü boyunca yapıştırılmış daha yüksek boyutlu bir hücre için aynı sayım, küreler arası bir dönüşümün derecesidir. Derece @sec:cell-degree kısmının konusudur ve @thm:cell-boundary-formula ile verilen hücresel sınır formülü sayımı kesinleştirir.

Hücrelerin alterne sayımı hikâyenin öteki yarısıdır. Yirmiyüzlü için $12 - 30 + 20 = 2$, iki hücreli küre için $1 - 0 + 1 = 2$'dir. Projektif düzlem için $1 - 1 + 1 = 1$, simit ve Klein şişesi için $1 - 2 + 1 = 0$'dır. Her durumda bu sayı, homoloji gruplarının ranklarının alterne toplamıdır. @thm:cell-euler-invariance bunu her sonlu CW kompleksi için ispatlar. O zaman sayım yalnızca uzaya, hatta yalnızca homotopi tipine bağlıdır.

Hücreler tek değildir ve hücresel kompleks bir değişmez değildir. $S^2$ küresinin iki hücreli hücre yapısı, yirmiyüzlü ve @fig:cw-sphere-cells içindeki, her boyutta iki hücreli yapı vardır. Hücresel kompleksleri farklıdır, yalnızca homolojileri aynıdır.

::: check chk:cell-examples
1. Küpün köşelerini, ayrıtlarını ve yüzlerini sayın ve alterne toplamın $2$ olduğunu kontrol edin.
2. $N_3$ yüzeyinin bir köşesi, $a_1$, $a_2$, $a_3$ olmak üzere üç ayrıtı ve $a_1 a_1 a_2 a_2 a_3 a_3$ kelimeli bir $2$-hücresi vardır. $2$-hücrenin hücresel sınırını ve $H_1(N_3)$ grubunu bulun.
3. $S^1 \vee S^1 \vee S^2$ kama toplamının bir $0$-hücresi, iki $1$-hücresi ve noktaya yapıştırılmış bir $2$-hücresi vardır. Hücresel kompleksinin simidinkiyle aynı olduğunu gösterin. İki uzay homotopi denk midir?
:::
