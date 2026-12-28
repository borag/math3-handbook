---
title: 12. mertebe
source: content/A3-groups/12-small-groups/05-cls-order-twelve.md
source_hash: "5006981d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

12\. mertebeden dört grup tanıdıktır. Bunlar devirli grup $\mathbb{Z}/12$, çarpım $\mathbb{Z}/2 \times \mathbb{Z}/6$, düzgün altıgenin simetrileri $D_6$ ve düzgün dörtyüzlünün dönmeleridir. Bölüm 2 bu dönmeleri $A_4$ ile özdeşleştirmişti (@sec:cos-converse). Beşinci grup daha az tanıdıktır. Bölüm 7 onu $\mathbb{Z}/3 \rtimes \mathbb{Z}/4$ yarı direkt çarpımı olarak kurmuştu (@ex:sdp-order-12). @fig:cls-profiles-twelve beş mertebe profilinin hepsinin farklı olduğunu gösterir.

::: figure fig:cls-profiles-twelve {fig=a3-cls-profiles-twelve width=0.75}
12\. mertebeden beş grubun mertebe profilleri. Her satır bir grubu, her sütun bir $d$ mertebesini gösterir. Disk, mertebesi $d$ olan elemanların sayısını verir ve alanı bu sayıyla orantılıdır. Mavi satırlar değişmeli gruplardır. Yalnızca $\mathrm{Dic}_3$ devirli olmadığı hâlde mertebesi 4 olan elemanlara sahiptir.
:::

## Disiklik grup

::: definition def:cls-dicyclic (Disiklik grup)
$\varphi_1(x) = -x$ olmak üzere $\mathbb{Z}/3 \rtimes_\varphi \mathbb{Z}/4$ yarı direkt çarpımına **disiklik grup** (dicyclic group) denir ve $\mathrm{Dic}_3$ ile gösterilir. Bu grupta $b = (1, 0)$ elemanının mertebesi 3, $y = (0, 1)$ elemanının mertebesi 4'tür ve $y b y^{-1} = b^{-1}$ olur. Her eleman, $0 \leq i < 3$ ve $0 \leq j < 4$ olmak üzere $b^i y^j$ biçimindedir.
:::

::: lean def:cls-dicyclic
:::

$y^2$ elemanı $\langle b \rangle$ üzerinde $\varphi_2 = \varphi_1^2$ ile etki eder ve bu, birim dönüşümdür. Yani $y^2$, $b$ ile ve $y$ ile değişmelidir, dolayısıyla merkezdedir. Mertebesi 2 olan tek elemandır: $j$ üssü tek sayı olan bir $b^i y^j$ elemanının mertebesi 4'tür, $j = 2$ ve $i \neq 0$ olan bir elemanın mertebesi ise 6'dır. Böylece $\mathrm{Dic}_3$ grubunun profili $1{:}1 \ 2{:}1 \ 3{:}2 \ 4{:}6 \ 6{:}2$ olur. Merkez $\{e, y^2\}$ kümesidir. Merkeze göre bölüm grubu, değişmeli olmayan 6. mertebeden bir gruptur, yani $S_3$'tür.

@fig:cls-dicyclic, $b$ ve $y$ üreteçleri için $\mathrm{Dic}_3$ grubunun Cayley çizgesini çizer. $\langle b \rangle$ alt grubunun dört yan kümesi üçgendir. $b^i y b = b^{i - 1} y$ olduğundan, $b$ ile sağdan çarpma $\langle b \rangle$ ve $\langle b \rangle y^2$ yan kümelerinin üçgenlerini bir yönde, diğer iki üçgeni öbür yönde döndürür.

::: figure fig:cls-dicyclic {fig=a3-cls-dicyclic width=0.6}
$b$ (mavi oklar) ve $y$ (turuncu oklar) üreteçleri için $\mathrm{Dic}_3$ grubunun Cayley çizgesi. Üçer noktalık dört küme, $\langle b \rangle y^j$ yan kümeleridir. Turuncu oklar üç halka çizer ve $y^4 = e$ olduğundan bunlar boyunca dört adım sizi başa getirir.
:::

$a = b y^2$ elemanının mertebesi 6'dır ve $x = y$ ile birlikte $x^2 = y^2 = a^3$ ve $x a x^{-1} = a^{-1}$ koşullarını sağlar. Dolayısıyla von Dyck teoremine göre $\mathrm{Dic}_3$, $\langle a, x \mid a^6, \ x^2 = a^3, \ x a x^{-1} = a^{-1} \rangle$ grubunun bir bölüm grubudur. $a^6$ ve $x^2 = a^3$ yerine $a^4$ ve $x^2 = a^2$ alınırsa aynı bağıntılar $Q_8$ grubunu verir (@exr:pres-quaternion). Her $n \geq 2$ için $a^{2n}$, $x^2 = a^n$ ve $x a x^{-1} = a^{-1}$ bağıntıları $4n$ mertebeli bir grubu, yani $\mathrm{Dic}_n$ disiklik grubunu tanımlar. $\mathrm{Dic}_2 = Q_8$ olur.

## Sınıflandırma

$S_4$ hakkında bir olguya ihtiyacımız var.

::: lemma lem:cls-s4-twelve ($S_4$ içindeki 12. mertebeden alt grup)
$S_4$ içindeki 12. mertebeden tek alt grup $A_4$'tür.
:::

::: proof
$H \leq S_4$ ve $|H| = 12$ olsun. $H$'nin indeksi 2'dir, bu yüzden $S_4$'ün her elemanının karesini içerir (@lem:cos-index-two-squares). Bir 3-devir olan $c$ elemanının mertebesi 3'tür, dolayısıyla $c = c^4 = (c^2)^2$ bir karedir. $(1\ 2\ 3\ 4)$ elemanının karesi $(1\ 3)(2\ 4)$ olur ve aynı biçimde $(1\ 2)(3\ 4)$ ile $(1\ 4)(2\ 3)$ de 4-devirlerin karesidir. Böylece $H$; $e$ elemanını, sekiz 3-devri ve ayrık iki transpozisyonun üç çarpımını içerir. Bunlar 12 elemandır ve hepsi çifttir, yani $H = A_4$.
:::

::: lean lem:cls-s4-twelve
:::

::: theorem thm:cls-order-twelve (12. mertebeden gruplar)
12\. mertebeden her grup, aşağıdakilerden tek birine izomorftur:
$$ \mathbb{Z}/12, \qquad \mathbb{Z}/2 \times \mathbb{Z}/6, \qquad A_4, \qquad D_6, \qquad \mathrm{Dic}_3 . $$
:::

::: proof
@fig:cls-profiles-twelve içindeki profillerin hepsi farklıdır, bu yüzden beş grubun hiçbir ikisi izomorf değildir. $|G| = 12 = 2^2 \cdot 3$ olsun. @thm:syl-third gereğince Sylow 3-alt gruplarının sayısı $n_3$, 4'ü böler ve 3 modülünde 1'e denktir, yani $n_3 = 1$ ya da $n_3 = 4$ olur.

*$n_3 = 1$ durumu.* Sylow 3-alt grubu $N$ normaldir. 4. mertebeden bir Sylow 2-alt grubu $H$ ile kesişimi $\{e\}$ olduğundan $H$ bir tümleyendir ve $G \cong \mathbb{Z}/3 \rtimes_\varphi H$ olur (@thm:sdp-internal-semidirect). @prop:cls-p-squared gereğince $H$, $\mathbb{Z}/4$ ya da $\mathbb{Z}/2 \times \mathbb{Z}/2$ grubudur ve $\varphi$, $H$'den $\operatorname{Aut}(\mathbb{Z}/3) = \{x \mapsto x, \ x \mapsto -x\}$ grubuna bir homomorfizmadır. @ex:sdp-order-12 bu seçimleri tek tek gözden geçirir. $H = \mathbb{Z}/4$ için aşikâr $\varphi$, $\mathbb{Z}/12$ grubunu verir, $\varphi_1(x) = -x$ ise $\mathrm{Dic}_3$ grubunu verir. $H = \mathbb{Z}/2 \times \mathbb{Z}/2$ için aşikâr $\varphi$, $\mathbb{Z}/3 \times \mathbb{Z}/2 \times \mathbb{Z}/2 \cong \mathbb{Z}/2 \times \mathbb{Z}/6$ verir. Diğer üç seçimin hepsi $D_6$ verir.

*$n_3 = 4$ durumu.* $P_1, \dots, P_4$ Sylow 3-alt grupları olsun. $G$ bunlar üzerinde eşlemeyle etki eder ve bu, bir $\psi : G \to S_4$ homomorfizması verir. @thm:syl-second gereğince etkinin tek yörüngesi vardır, bu yüzden $P_1$'in sabitleyeni $N_G(P_1)$ 4 indeksli, yani 3. mertebedendir. $P_1$'i içerir, dolayısıyla $P_1$'e eşittir. Aynısı her $P_i$ için geçerlidir. $\psi$'nin çekirdeği her $P_i$'yi sabit tutar, bu yüzden $P_1 \cap P_2$ içinde kalır. Farklı iki 3. mertebeden alt grup yalnızca $e$'de kesiştiğinden bu kesişim $\{e\}$'dir. Böylece $\psi$ birebirdir ve $G$, görüntüsü olan $S_4$ içindeki 12. mertebeden bir alt gruba izomorftur. @lem:cls-s4-twelve gereğince bu görüntü $A_4$'tür.
:::

İkinci durum $A_4$ hakkında daha fazla şey gösterir. Dört Sylow 3-alt grubu mertebesi 3 olan sekiz eleman içerir. Kalan dört eleman, tek Sylow 2-alt grubu olan $\{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ kümesini oluşturur. @fig:cls-tetrahedron-a4 içindeki dörtyüzlüde Sylow 3-alt grupları, bir köşeden ve karşı yüzün merkezinden geçen dört eksen etrafındaki dönmelerdir. Mertebesi 2 olan elemanlar, karşılıklı ayrıtların orta noktalarından geçen üç eksen etrafındaki yarım dönüşlerdir.

::: figure fig:cls-tetrahedron-a4 {fig=a3-cls-tetrahedron-a4 width=0.9}
Düzgün dörtyüzlünün dönmeleri olarak $A_4$. (a) Bir köşeden ve karşı yüzün merkezinden geçen eksen. $120^\circ$ ve $240^\circ$ dönmelerinin mertebesi 3'tür ve böyle dört eksen sekiz eleman verir. (b) Karşılıklı iki ayrıtın orta noktalarından geçen eksen. Yarım dönüşün mertebesi 2'dir ve böyle üç eksen üç eleman verir.
:::

Demek ki 12. mertebeden beş grup $n_3$ değerine göre ayrılır. Dördünde Sylow 3-alt grubu normaldir ve bu gruplar ondan ve 4. mertebeden bir gruptan kurulur. $A_4$ grubunda ise normal olan Sylow 2-alt grubudur ve $A_4 \cong (\mathbb{Z}/2 \times \mathbb{Z}/2) \rtimes \mathbb{Z}/3$ olur. Burada bir 3-devir, mertebesi 2 olan üç elemanı permüte eder.

::: check chk:cls-order-twelve
1. $D_6$ içinde mertebesi 6 olan bir eleman bulun ve $D_6$ grubunun mertebesi 4 olan hiçbir elemanı olmadığını gösterin.
2. @def:cls-dicyclic içindeki gibi $G = \mathbb{Z}/3 \rtimes \mathbb{Z}/4$ olsun. $(b y)^2$ değerini ve $b y$ elemanının mertebesini hesaplayın.
3. 12\. mertebeden beş grubun hangilerinde Sylow 2-alt grubu normaldir?
:::
