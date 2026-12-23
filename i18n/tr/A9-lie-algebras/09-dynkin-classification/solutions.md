---
title: "Çözümler"
source: content/A9-lie-algebras/09-dynkin-classification/solutions.md
source_hash: "72008e18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dynk-opening
1. Satırlar $(2, -1, 0)$, $(-1, 2, -2)$ ve $(0, -1, 2)$'dir. Ok $2$'den $3$'e gider, dolayısıyla $\alpha_3$ kısadır.
2. $B_6$ ve $C_6$ için $6 \cdot 13 = 78$'dir ve $E_6$'nınki $78$'dir. $n(n + 2) = 78$ denkleminin tam sayı çözümü yoktur; $n(2n - 1) = 78$ denkleminin de yoktur.
3. $2$ köklü $A_1$, $12$ köklü $A_3$ ve her biri $18$ köklü $B_3$ ile $C_3$. $A_5$'in $30$, $D_5$'in $40$, $B_5$ ve $C_5$'in $50$, $E_7$'nin $126$ kökü vardır.
:::

::: answer chk:dynk-cartan-matrix
1. Satırlar $(2, -1, 0)$, $(-1, 2, -1)$ ve $(0, -2, 2)$'dir. Determinant $2 \cdot (4 - 2) - (-1)(-2 - 0) = 4 - 2 = 2$'dir.
2. Yükseklik $2$: $r = 0$ ve $\langle\alpha_1, \alpha_2\rangle = -2$'dir, dolayısıyla $\alpha_1 + \alpha_2$ bir köktür. $\alpha_1$'in $\alpha_2$ boyunca dizisinde $q = 2$'dir, dolayısıyla $\alpha_1 + 2\alpha_2$, yüksekliği $3$ olan bir köktür ve $\alpha_1 + 3\alpha_2$ kök değildir. $\alpha_2$'nin $\alpha_1$ boyunca dizisinde $q = 1$'dir, dolayısıyla $2\alpha_1 + \alpha_2$ kök değildir. $\beta = \alpha_1 + 2\alpha_2$ ve $\alpha_1$ için $\langle\beta, \alpha_1\rangle = 2 - 2 = 0$'dır ve $2\alpha_2$ bir kök olmadığından $r = 0$'dır. Demek ki $q = 0$'dır. Pozitif kökler $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$ ve $\alpha_1 + 2\alpha_2$'dir.
3. Hayır. Üç sütunun toplamı $0$'dır, dolayısıyla determinant $0$'dır. Coxeter çizgesi bir üçgen olurdu.
:::

::: answer chk:dynk-diagrams
1. $B_2$ için iki çizgi ve $\varepsilon_2$ kısa olduğundan $1$'den $2$'ye bir ok vardır. $C_2$ için, $2\varepsilon_2$ uzun olduğundan ok $2$'den $1$'e gider. İki köşenin yer değiştirmesi bir izomorfizmadır, dolayısıyla diyagramlar aynıdır.
2. @exr:rsys-dual gereğince $\alpha_i^\vee$ eş kökleri $\Phi^\vee$'nin bir tabanını oluşturur. Dual köklerin eşleme sayıları $\langle\alpha^\vee, \beta^\vee\rangle = \langle\beta, \alpha\rangle$'dır. Demek ki matrisin devriği alınır, ayrıtlar kalır ve her ok ters çevrilir.
3. @prop:dynk-connected gereğince diyagram bağlantılıdır. Bir köşeyle başlayın ve ötekileri, her biri daha önceki bir köşeyle birleştirilmiş olacak biçimde birer birer ekleyin. $n - 1$ adımın her biri en az bir yeni birleştirilmiş köşe çifti verir.
:::

::: answer chk:dynk-admissible
1. İki. 4. kural gereğince başka hiçbir ayrıt $u$'ya ya da $v$'ye değmez ve çizge bağlantılıdır.
2. Çizgenin $n_1, \dots, n_m$ elemanlı $m$ bileşeni olsun. 1. ve 2. kural gereğince $k$ bileşeninde en çok $n_k - 1$ birleştirilmiş çift vardır. Demek ki en çok $n - m$ birleştirilmiş çift vardır. $n - 1$ tane varsa $m = 1$'dir.
3. Bir çift katlı ayrıt ile bir dallanma noktasını, aralarındaki yol olabildiğince kısa olacak biçimde seçin. Yolun ayrıtları teklidir. Onu tek bir köşeye büzün. Bu köşede çift katlı ayrıtın iki ayrıtı ve dallanma noktasından gelen en az iki ayrıt daha vardır. Demek ki en az dört ayrıt vardır ve bu, 4. kuralla çelişir. Çift katlı ayrıt dallanma noktasının kendisindeyse baştan beri en az dört ayrıt vardır.
:::

::: answer chk:dynk-classification-diagrams
1. $p + q + r = 9$ ve $r = 2$, $(5, 2, 2)$ ve $(4, 3, 2)$'yi verir. Bunlar $D_7$ ve $E_7$'dir.
2. Burada $p = 2$ ve $q = 3$'tür, dolayısıyla $(p - 1)(q - 1) = 2$'dir. @thm:dynk-diagrams teoreminin ispatının 3. adımında bu sayı $2$'den küçük olmalıdır.
3. Bütün ayrıtlar tekli olduğundan matrisi ortadaki köşenin numarası belirler. Demek ki $4$ matris vardır. Bu $4!/6$'dır; burada $6$, diyagramın simetrilerinin sayısıdır.
:::

::: answer chk:dynk-construction
1. $24$ pozitif kök vardır ve boyut $4 + 48 = 52$'dir.
2. En yüksek kök $\varepsilon_1 + \varepsilon_2$'dir. Ona ortogonal olan kökler $\pm(\varepsilon_1 - \varepsilon_2)$ ve $\pm\varepsilon_3$'tür. Bunlar $A_1 \times A_1$'i oluşturur.
3. $\beta$'nın yüksekliği $(\gamma, \beta)$'dır. Kısa kökler için en büyük değer, $\varepsilon_1$'deki $8$'dir, çünkü koordinatları yarım tam sayı olan vektörler en çok $\tfrac12(8 + 3 + 2 + 1) = 7$ verir. Demek ki kök $\varepsilon_1 = \alpha_1 + 2\alpha_2 + 3\alpha_3 + 2\alpha_4$'tür.
:::

::: answer chk:dynk-isomorphism
1. Burada $c_{12} = -1$ ve $c_{21} = -3$'tür. Demek ki $(\operatorname{ad} e_1)^4(e_2) = 0$ ve $(\operatorname{ad} e_2)^2(e_1) = 0$'dır; $f_1$ ve $f_2$ için de aynısı geçerlidir.
2. $\varphi(\beta) = -\beta$ dönüşümü $\Phi$'den $\Phi$'ye bir izomorfizmadır. @thm:dynk-isomorphism teoremini $L' = L$, $H' = H$ ve bu $\varphi$ ile uygulayın.
3. $i = 1$ ve $j = 2$ için yanlış üs $1 - c_{12} = 2$'dir. Bu $[e_1, [e_1, e_2]] = 0$ verirdi, ama bu eleman $2E_{13}$'tür. $f_i$'ler için $i = 1$ ve $j = 2$ olan bağıntı da aynı biçimde bozulur.
:::

::: answer chk:dynk-classification
1. $4 \cdot 9 = 36$ olduğundan $\mathfrak{so}_9$ ve $\mathfrak{sp}_8$. Rankı $4$ olan öteki cebirlerin boyutları $24$, $28$ ve $52$'dir. Kök sistemini bulun ve kısa kökleri sayın: $B_4$'te $8$, $C_4$'te $24$ tane vardır.
2. Birinci adım. $\mathbb{R}$ üzerinde, bir toral alt cebirin bir elemanının $\operatorname{ad}$'ı $\mathbb{C}$ üzerinde köşegenleştirilebilirdir, ama özdeğerleri gerçek olmak zorunda değildir. Demek ki $\mathbb{R}$ üzerinde kök uzaylarına bir ayrışım olmayabilir. Örneğin $\mathfrak{so}_3(\mathbb{R})$, $\operatorname{ad}$'ı $\mathbb{R}$ üzerinde köşegenleştirilebilir olan sıfırdan farklı hiçbir eleman içermez. $\mathfrak{sl}_2(\mathbb{R})$'ye izomorf değildir, ama $\mathbb{C}$ üzerinde ikisi de $\mathfrak{sl}_2$ olur.
3. Boyutu en çok $11$ olan basit cebirlerin boyutları $3$, $8$ ve $10$'dur. $11$'e eşit olan biricik toplam $8 + 3$'tür. Demek ki biricik cebir $\mathfrak{sl}_3 \oplus \mathfrak{sl}_2$'dir.
:::

::: answer chk:dynk-ade
1. $12$; bu, $D_4$'ün pozitif köklerinin sayısıdır.
2. $q(d) = 4 + 4 - 8 = 0$'dır. Bu $1$'den küçüktür, dolayısıyla bu boyut vektörüne sahip temsillerin sonsuz sayıda sınıfı vardır. Çizge, listede olmayan, dört ayrıtlı köşedir.
3. $\beta_1 = \tfrac12(\alpha_1 + \alpha_3)$ ve $\beta_2 = \alpha_2$ olsun. O zaman $(\beta_1, \beta_1) = 1$, $(\beta_2, \beta_2) = 2$ ve $(\beta_1, \beta_2) = -1$'dir. Matrisin satırları $(2, -1)$ ve $(-2, 2)$'dir ve bu $C_2$'dir.
:::

## Alıştırmalar

::: solution exr:dynk-b3-c3
Tabanlar $\varepsilon_1 - \varepsilon_2, \varepsilon_2 - \varepsilon_3$ ve sonra $B_3$ için $\varepsilon_3$, $C_3$ için $2\varepsilon_3$'tür. Matrisler şunlardır:
$$ B_3: \begin{pmatrix} 2 & -1 & 0 \\ -1 & 2 & -2 \\ 0 & -1 & 2 \end{pmatrix}, \qquad C_3: \begin{pmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -2 & 2 \end{pmatrix} . $$
Her biri ötekinin devriğidir. $\varepsilon_i \pm \varepsilon_j$'nin dual kökü kendisidir ve $\varepsilon_3$'ün dual kökü $2\varepsilon_3$'tür. Demek ki $B_3$'ün tabanının dual kökleri $C_3$'ün tabanıdır. $\langle\alpha^\vee, \beta^\vee\rangle = \langle\beta, \alpha\rangle$ eşitliğinden devrik matrisi elde ederiz.
:::

::: solution exr:dynk-det-an
$n = 1$ için determinant $2$, $n = 2$ için $4 - 1 = 3$'tür. Daha büyük $n$ için determinantı değiştirmeyen satır işlemleri kullanın. $2$. satıra $1$. satırın $\tfrac12$ katını ekleyin. $2$. satırın köşegen elemanı $2$, $2 - \tfrac12 = \tfrac32$ olur ve ondan önceki eleman $0$ olur. $3$. satıra yeni $2$. satırın $\tfrac23$ katını ekleyin. Köşegen elemanı $2 - \tfrac23 = \tfrac43$ olur. $4$. satıra yeni $3$. satırın $\tfrac34$ katını ekleyin ve $2 - \tfrac34 = \tfrac54$ elde edin. Matris artık üst üçgendir. Demek ki determinantlar $2$, sonra $2 \cdot \tfrac32 = 3$, sonra $3 \cdot \tfrac43 = 4$ ve $4 \cdot \tfrac54 = 5$'tir. Her durumda $n + 1$'dirler.
:::

::: solution exr:dynk-rank-two-dim
Basit bir cebirin kök sistemi indirgenemezdir. @thm:rsys-rank-two gereğince rankı $2$ olan indirgenemez kök sistemleri, $6$, $8$ ve $12$ köklü $A_2$, $B_2$ ve $G_2$'dir. Boyut, $2$ ile kök sayısının toplamıdır, dolayısıyla $8$, $10$ ya da $14$'tür. Üçü de $\mathfrak{sl}_3$, $\mathfrak{so}_5$ ve $\mathfrak{g}_2$ için ortaya çıkar. Yarı basit olan ama basit olmayan cebirin kök sistemi $4$ köklü $A_1 \times A_1$'dir. Bu cebir, boyutu $6$ olan $\mathfrak{sl}_2 \oplus \mathfrak{sl}_2$'dir.
:::

::: solution exr:dynk-delete
Diyagram, $2$ köşesi $4$ ile birleştirilmiş olan $1, 3, 4, 5, 6, 7, 8$ zinciridir.

| Silinen köşe | Bileşenler | Tip |
| --- | --- | --- |
| $1$ | $\{2, \dots, 8\}$ | $D_7$ |
| $2$ | $\{1, 3, 4, 5, 6, 7, 8\}$ | $A_7$ |
| $3$ | $\{1\}$, $\{2, 4, 5, 6, 7, 8\}$ | $A_1$, $A_6$ |
| $4$ | $\{1, 3\}$, $\{2\}$, $\{5, 6, 7, 8\}$ | $A_2$, $A_1$, $A_4$ |
| $5$ | $\{1, 2, 3, 4\}$, $\{6, 7, 8\}$ | $A_4$, $A_3$ |
| $6$ | $\{1, 2, 3, 4, 5\}$, $\{7, 8\}$ | $D_5$, $A_2$ |
| $7$ | $\{1, \dots, 6\}$, $\{8\}$ | $E_6$, $A_1$ |
| $8$ | $\{1, \dots, 7\}$ | $E_7$ |
:::

::: solution exr:dynk-connected
1. Diyagram bağlantılıdır. Demek ki basit kökleri, $k \geq 2$ olan her $\beta_k$ daha önceki biriyle birleştirilmiş olacak biçimde $\beta_1, \dots, \beta_n$ olarak sıralayabiliriz. $\sigma_k = \beta_1 + \dots + \beta_k$'nin bir kök olduğunu tümevarımla gösteririz. Bu $k = 1$ için geçerlidir. $\sigma_k$ bir kök ise $(\sigma_k, \beta_{k+1})$, $\leq 0$ olan sayıların bir toplamıdır ve bunların en az biri negatiftir. Ayrıca basit kökler bağımsız olduğundan $\beta_{k+1} \neq \pm\sigma_k$'dir. Demek ki @cor:rsys-difference gereğince $\sigma_{k+1} = \sigma_k + \beta_{k+1}$ bir köktür. $k = n$ için bu, iddiadır.

2. $\Phi$'nin, birbirine ortogonal olan boş olmayan $\Phi_1$ ve $\Phi_2$ kümelerinin birleşimi olduğunu varsayalım. Her basit kök bunlardan birindedir. İkisi de basit kök içerir: $\Phi_2$ hiçbir basit kök içermeseydi elemanları $E$'nin bir tabanına ortogonal olurdu. $\sigma = \alpha_1 + \dots + \alpha_n$ kökünü $\sigma_1 + \sigma_2$ olarak yazın; burada $\sigma_k$, $\Phi_k$'deki basit köklerin toplamıdır. (B1) gereğince ikisi de sıfırdan farklıdır. $\sigma \in \Phi_1$ olduğunu varsayabiliriz. O zaman $\sigma$, $\Phi_2$'ye ortogonaldir, dolayısıyla $0 = (\sigma, \sigma_2) = (\sigma_2, \sigma_2) > 0$'dır, bir çelişki.

3. $\Delta = \Delta_1 \cup \Delta_2$ iki parça olsun. Bunlar birbirine ortogonaldir. Her pozitif kökün $\Delta_1$'in bir bileşimi ya da $\Delta_2$'nin bir bileşimi olduğunu iddia ediyoruz. Değilse ikisi de olmayan bir kök için @prop:rsys-add-simple önermesinin 2. maddesindeki kısmi toplamları alın. İlk kısmi toplam bir basit köktür. Demek ki bir adımda, bir parçanın, diyelim $\Delta_1$'in, bir bileşimi olan bir $\beta$ kökünden, $\alpha \in \Delta_2$ olmak üzere bir $\beta + \alpha$ köküne gideriz. $\beta - \alpha$'nın katsayılarında her iki işaret de bulunduğundan, $\beta$'nın $\alpha$ boyunca dizisinde $r = 0$'dır. Ayrıca $\langle\beta, \alpha\rangle = 0$'dır. Demek ki @prop:rsys-strings gereğince $q = r - 0 = 0$'dır ve $\beta + \alpha$ bir kök değildir. Bu bir çelişkidir. Demek ki $\Phi$, $\Delta_1$'in gerdiği uzaydaki kökler ile $\Delta_2$'nin gerdiği uzaydaki köklerin birleşimidir. İki küme boş değildir ve birbirine ortogonaldir, dolayısıyla $\Phi$ indirgenebilirdir.
:::

::: solution exr:dynk-rules
1. Döngünün $k$ köşesi olsun. En az $k$ birleştirilmiş çifti vardır ve bunların her biri için $2(u, u') \leq -1$'dir. Demek ki $(x, x) \leq k - k = 0$'dır. Ama $U$ bağımsız olduğundan $x \neq 0$'dır. Demek ki döngü yoktur.

2. Döngü olmadığından, $j > i + 1$ olan iki $v_i$ ve $v_j$ köşesi birleştirilmiş değildir. Demek ki $v = \sum v_i$ için $(v, v) = k - (k - 1) = 1$'dir. 1. madde gereğince ayrıca her $u_j$, zincirin yalnızca bir köşesiyle birleştirilmiştir, dolayısıyla $(v, u_j) = -\sqrt{m_j}/2$'dir. Şunu elde ederiz:
$$ (x, x) = 4(v, v) + 4\sum_j \sqrt{m_j}\,(v, u_j) + \Bigl(\sum_j \sqrt{m_j}\,u_j, \sum_j \sqrt{m_j}\,u_j\Bigr) . $$
Birinci terim $4$, ikincisi $-2\sum m_j$'dir. Zincirle birleştirilmiş iki farklı $u_j$ birbiriyle birleştirilmiş değildir, çünkü bu bir döngüyü kapatırdı. Demek ki son terim $\sum m_j$'dir. Hepsi birlikte $(x, x) = 4 - \sum m_j$'dir. $x \neq 0$ olduğundan bu pozitiftir ve $\sum m_j \leq 3$'tür.

3. $k = 1$ için zincir tek bir köşedir ve $\sum m_j$, o köşedeki ayrıtların sayısıdır. Bu, 4. kuraldır. @thm:dynk-diagrams teoreminin ispatının 2. adımında iki özel yer ve bunların arasında tekli ayrıtlardan oluşan bir zincir vardır. Zincirden her ucunda en az iki ayrıt çıkar, ya da zincirin biricik köşesinden en az dört ayrıt çıkar. Demek ki $\sum m_j \geq 4$'tür ve 2. madde, yeni bir kabul edilebilir küme olmadan çelişkiyi verir.
:::

::: solution exr:dynk-highest-g2
$\langle\alpha_1, \alpha_2\rangle = -1$ ve $\langle\alpha_2, \alpha_1\rangle = -3$'tür. $\alpha_2$'nin $\alpha_1$ boyunca dizisinde $r = 0$ ve $q = 3$'tür. Demek ki $\alpha_1 + \alpha_2$, $2\alpha_1 + \alpha_2$ ve $3\alpha_1 + \alpha_2$ köktür. $\beta = 3\alpha_1 + \alpha_2$ olsun. O zaman $\langle\beta, \alpha_2\rangle = -3 + 2 = -1$'dir ve $\beta - \alpha_2 = 3\alpha_1$ bir kök değildir. Demek ki $q = 1$'dir ve $\theta = 3\alpha_1 + 2\alpha_2$ bir köktür.

Şimdi $\theta$'yı test ederiz. $\langle\theta, \alpha_1\rangle = 6 - 6 = 0$'dır ve $\theta - \alpha_1 = 2(\alpha_1 + \alpha_2)$ bir kök değildir. Demek ki $r = q = 0$'dır ve $\theta + \alpha_1$ bir kök değildir. $\langle\theta, \alpha_2\rangle = -3 + 4 = 1$'dir. Burada $\theta - \alpha_2$ bir köktür ve $\theta - 2\alpha_2$ değildir, dolayısıyla $r = 1$ ve $q = 0$'dır. Demek ki $\theta + \alpha_2$ bir kök değildir. @prop:dynk-highest gereğince $\theta$ en yüksek köktür.

$12$ kök vardır, dolayısıyla pozitif kökler $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$, $2\alpha_1 + \alpha_2$, $3\alpha_1 + \alpha_2$ ve $\theta$'dır. $(\alpha_1, \alpha_1) = 2$, $(\alpha_2, \alpha_2) = 6$ ve $(\alpha_1, \alpha_2) = -3$ alın. O zaman $a\alpha_1 + b\alpha_2$'nin uzunluğunun karesi $2a^2 - 6ab + 6b^2$'dir. Bu, $\alpha_1$, $\alpha_1 + \alpha_2$ ve $2\alpha_1 + \alpha_2$ için $2$, öteki üçü için $6$'dır. Demek ki kısa köklerin en yükseği $2\alpha_1 + \alpha_2$'dir.
:::

::: solution exr:dynk-so6
1. $\Lambda^4V$'yi $e_1 \wedge e_2 \wedge e_3 \wedge e_4$ gerer, dolayısıyla $B$ tanımlıdır ve çift doğrusaldır. $(v \wedge w) \wedge (v' \wedge w') = (v' \wedge w') \wedge (v \wedge w)$'dir, çünkü iki vektörü öteki ikisinin yanından geçirir ve dört yer değiştirme yaparız. Demek ki $B$ simetriktir. $i < j$ olan $e_i \wedge e_j$ tabanında her vektör için, öteki iki indisin vektörüyle $B = \pm1$, bütün ötekilerle $B = 0$'dır. Demek ki $B$ dejenere değildir.

2. $x$ matrisi $\Lambda^4V$ üzerinde dört çarpan üzerinden alınan toplamla etki eder ve bu, $\operatorname{tr}(x) = 0$ ile çarpmadır. Etki çarpım kuralına uyar, dolayısıyla $x\omega \wedge \omega' + \omega \wedge x\omega' = x(\omega \wedge \omega') = 0$'dır.

3. 2\. madde gereğince etki, $\mathfrak{sl}_4$'ten, 2. maddenin denklemini sağlayan doğrusal dönüşümlerin $\mathfrak{so}(\Lambda^2V, B)$ cebirine bir homomorfizma verir. Çekirdeği bir idealdir. $E_{12}(e_2 \wedge e_3) = e_1 \wedge e_3 \neq 0$ olduğundan çekirdek $\mathfrak{sl}_4$'ün tamamı değildir. $\mathfrak{sl}_4$ basit olduğundan çekirdek $0$'dır. $\Lambda^2V$ uzayının boyutu $6$'dır. $\mathbb{C}$ üzerinde, bu uzaydaki dejenere olmayan herhangi iki simetrik form bir taban değiştirmeyle ayrılır, dolayısıyla $\mathfrak{so}(\Lambda^2V, B) \cong \mathfrak{so}_6$'dır. İki cebirin de boyutu $15$'tir, dolayısıyla birebir olan dönüşüm bir izomorfizmadır.
:::

::: solution exr:dynk-serre-sl3
$h_1 = E_{11} - E_{22}$ ve $h_2 = E_{22} - E_{33}$'tür. Bunlar köşegendir, dolayısıyla (S1) geçerlidir. (S2) için $[E_{12}, E_{32}] = 0$ ve $[E_{23}, E_{21}] = 0$ olduğunu hesaplarız. (S3) için, köşegen bir $h$ matrisiyle $[h, E_{ij}] = (h_{ii} - h_{jj})E_{ij}$ eşitliğini kullanırız. Demek ki $[h_1, e_1] = 2e_1$, $[h_1, e_2] = -e_2$, $[h_2, e_1] = -e_1$ ve $[h_2, e_2] = 2e_2$'dir. $f_i$'lerin işaretleri terstir. (S4) için üs $2$'dir. $[e_1, e_2] = E_{13}$'tür. O zaman $[E_{12}, E_{13}] = 0$ ve $[E_{23}, E_{13}] = 0$'dır. Devrik alma, $f_i$'ler için bağıntıları verir.

Elemanlar $\mathfrak{sl}_3$'ü üretir: $E_{13} = [e_1, e_2]$ ve $E_{31} = [f_2, f_1]$ elde ederiz. $e_1, e_2, f_1, f_2, h_1, h_2$ ile birlikte bunlar $8$ bağımsız elemandır.
:::

::: solution exr:dynk-serre-so5
$B_2$'nin kökleri $\pm\varepsilon_1 \pm \varepsilon_2$, $\pm\varepsilon_1$ ve $\pm\varepsilon_2$'dir. @prop:rtsp-string önermesinin 3. maddesini kullanırız: toplam bir kök ise iki kök uzayının parantezi, toplamın kök uzayının tamamıdır. Toplam ne bir kök ne de $0$ ise parantez $0$'dır.

- $\alpha_1 + \alpha_2 = \varepsilon_1$ bir köktür, ama $2\alpha_1 + \alpha_2 = 2\varepsilon_1 - \varepsilon_2$ değildir. Demek ki $[e_1, [e_1, e_2]] = 0$'dır.
- $\alpha_1 + 2\alpha_2 = \varepsilon_1 + \varepsilon_2$ bir köktür. Demek ki $[e_2, [e_2, e_1]] \neq 0$'dır.
- $\alpha_1 + 3\alpha_2 = \varepsilon_1 + 2\varepsilon_2$ bir kök değildir. Demek ki $[e_2, [e_2, [e_2, e_1]]] = 0$'dır.

$h_1$ elemanı $e_2$ üzerinde $\langle\alpha_2, \alpha_1\rangle = c_{21} = -1$ ile, $h_2$ ise $e_1$ üzerinde $\langle\alpha_1, \alpha_2\rangle = c_{12} = -2$ ile etki eder. @ex:dynk-serre-sp4 örneğinde bu iki sayı $-2$ ve $-1$'dir. Cebirler izomorftur, ama izomorfizma basit köklerin $1$ ve $2$ numaralarının yerlerini değiştirir.
:::

::: solution exr:dynk-diagrams
1. 3\. kural gereğince döngü yoktur. Şu yerlerden iki tane olduğunu varsayalım: çok katlı ayrıtlar ya da üç komşusu olan köşeler. @exr:dynk-rules alıştırmasının 3. maddesinin çözümündeki gibi, birbirine en yakın iki yer arasındaki zincirin öteki köşelere giden en az dört ayrıtı vardır ve bu, o alıştırmanın 2. maddesiyle çelişir. Demek ki böyle en çok bir yer vardır. 4. kural gereğince hiçbir köşenin dört komşusu yoktur. Üç katlı bir ayrıt varsa, 4. kural gereğince ona başka hiçbir ayrıt değmez ve çizge bir çifttir. Çift katlı bir ayrıt varsa çizge bir zincirdir. Üç komşusu olan bir köşe varsa çizge $T_{p,q,r}$'dir. Böyle bir yer yoksa çizge tekli ayrıtlardan oluşan bir zincirdir.

2. Yalnızca tekli ayrıtlarla $x = \sum c_u u$ olsun. O zaman $2(x, u) = 2c_u - \sum c_{u'}$'dür; burada toplam, $u$'nun $u'$ komşuları üzerinden alınır. Bu sayıların hepsi $0$ ise $(x, x) = \sum c_u(x, u) = 0$'dır. Demek ki her köşenin katsayısının, komşularının katsayılarının toplamının yarısı olduğu katsayılara ihtiyacımız vardır. Kollar merkezin yanından başlasın ve uca doğru gitsin.

| Ağaç | Merkez | Birinci kol | İkinci kol | Üçüncü kol |
| --- | --- | --- | --- | --- |
| $T_{3,3,3}$ | $3$ | $2, 1$ | $2, 1$ | $2, 1$ |
| $T_{4,4,2}$ | $4$ | $3, 2, 1$ | $3, 2, 1$ | $2$ |
| $T_{6,3,2}$ | $6$ | $5, 4, 3, 2, 1$ | $4, 2$ | $3$ |

Merkezlerde $6 = 2 + 2 + 2$, $8 = 3 + 3 + 2$ ve $12 = 5 + 4 + 3$ olduğunu kontrol ederiz. Kollar boyunca koşul açıktır.

3. Zincir $u_1, u_2, u_3, v_2, v_1$ ve çift katlı ayrıt $u_3$ ile $v_2$ arasında olsun. $x = u_1 + 2u_2 + 3u_3 + 2\sqrt2\,v_2 + \sqrt2\,v_1$ koyalım. O zaman $(x, u_1) = 1 - 1 = 0$ ve $(x, u_2) = 2 - \tfrac12 - \tfrac32 = 0$'dır. Çift katlı ayrıtta
$$ (x, u_3) = 3 - \tfrac12 \cdot 2 - \tfrac{\sqrt2}{2} \cdot 2\sqrt2 = 0, \qquad (x, v_2) = 2\sqrt2 - \tfrac{\sqrt2}{2} \cdot 3 - \tfrac12\sqrt2 = 0 . $$
Ayrıca $(x, v_1) = \sqrt2 - \tfrac12 \cdot 2\sqrt2 = 0$'dır. Demek ki $(x, x) = 0$'dır.

4. Kabul edilebilir bir küme bağımsızdır, dolayısıyla gerdiği uzayda, uzunluğu $0$ olan bir $x \neq 0$ vektörü içermez. 1. kural gereğince çizge, 2. ve 3. maddenin dört çizgesinden hiçbirini içermez. $p \geq q \geq r \geq 2$ olan $T_{p,q,r}$'yi ele alın. $T_{3,3,3}$'ü içermez, dolayısıyla $r = 2$'dir. $T_{4,4,2}$'yi içermez, dolayısıyla $q \leq 3$'tür. $q = 3$ ise $T_{6,3,2}$'yi içermez, dolayısıyla $p \leq 5$'tir. Demek ki $D_n$, $E_6$, $E_7$ ve $E_8$ olan $T_{p,2,2}$, $T_{3,3,2}$, $T_{4,3,2}$ ve $T_{5,3,2}$ kalır. Şimdi, bir yanında $p$, öteki yanında $q \leq p$ köşe bulunan çift katlı ayrıtlı bir zinciri ele alın. 3. maddenin zincirini içermez, dolayısıyla $q = 1$ ya da $p = q = 2$'dir. Tekli ayrıtlı bir zincir $A_n$'dir.

Tekli bir ayrıtın oku yoktur. Köşelerin yer değiştirmesi oku ters çevirdiğinden, üç katlı ayrıtlı çiftin ve çift katlı ayrıtlı çiftin her birinin yalnızca bir diyagramı vardır. Bunlar $G_2$ ve $B_2$'dir. $n \geq 3$ köşeli ve çift katlı ayrıtı bir uçta olan bir zincir için iki ok vardır. Zincirin ucuna doğru giden ok $B_n$'yi, ondan uzağa giden ok $C_n$'yi verir. Çizgenin biricik izomorfizması birim dönüşümdür, dolayısıyla ikisi farklıdır. $p = q = 2$ için zincirin ters çevrilmesi iki okun yerlerini değiştirir, dolayısıyla yalnızca bir $F_4$ diyagramı vardır.
:::

::: solution exr:dynk-cartan-determines
$C$ ortak Cartan matrisi olsun. O zaman $s_i(\alpha_j) = \alpha_j - c_{ji}\alpha_i$ ve $s'_i(\alpha'_j) = \alpha'_j - c_{ji}\alpha'_i$'dür. Demek ki her $j$ için $f(s_i(\alpha_j)) = s'_i(f(\alpha_j))$'dir. $\alpha_j$'ler bir taban oluşturur, dolayısıyla $f \circ s_i = s'_i \circ f$'dir.

@prop:rsys-add-simple önermesinin 3. maddesi gereğince bir pozitif kök, bir $w = s_{i_1} \cdots s_{i_p}$ çarpımı için $\beta = w(\alpha_j)$'dir. $w' = s'_{i_1} \cdots s'_{i_p}$ olsun. O zaman (R3) gereğince $f(\beta) = w'(\alpha'_j)$, $\Phi'$'nün bir köküdür. Negatifleriyle birlikte $f(\Phi) \subseteq \Phi'$ elde ederiz. $f^{-1}$ için aynı akıl yürütme $f(\Phi) = \Phi'$ verir.

$w$ iç çarpımı koruduğundan $s_\beta$ dönüşümü $w s_j w^{-1}$'dir. Aynı biçimde $s'_{f(\beta)} = w' s'_j w'^{-1}$'dir. $f \circ w = w' \circ f$'den $f \circ s_\beta = s'_{f(\beta)} \circ f$ elde ederiz. Bir $\gamma$ kökü için iki tarafı $\gamma$'ya uygular ve şunu elde ederiz:
$$ f(\gamma) - \langle\gamma, \beta\rangle f(\beta) = f(\gamma) - \langle f(\gamma), f(\beta)\rangle f(\beta) . $$
Demek ki $\langle\gamma, \beta\rangle = \langle f(\gamma), f(\beta)\rangle$'dır. Negatif $\beta$ için iki taraf da işaret değiştirir. Demek ki $f$, kök sistemlerinin bir izomorfizmasıdır.
:::

::: solution exr:dynk-f4
1. $|T(x)|^2 = \tfrac14\bigl((x_1 + x_2)^2 + (x_1 - x_2)^2 + (x_3 + x_4)^2 + (x_3 - x_4)^2\bigr) = \tfrac12|x|^2$'dir. Uzun vektörlerin görüntüleri $T(\varepsilon_1 + \varepsilon_2) = \varepsilon_1$, $T(\varepsilon_1 - \varepsilon_2) = \varepsilon_2$, $T(\varepsilon_3 + \varepsilon_4) = \varepsilon_3$ ve $T(\varepsilon_3 - \varepsilon_4) = \varepsilon_4$'tür. $i \in \{1, 2\}$ ve $j \in \{3, 4\}$ için $T(\pm\varepsilon_i \pm \varepsilon_j)$'nin bütün koordinatları $\pm\tfrac12$'dir. $T$ dönüşümü birebirdir, dolayısıyla bu $16$ vektörün $16$ farklı görüntüsü vardır. Demek ki $T(\Phi_l) = \Phi_s$'dir. Bir hesap $T(T(x)) = \tfrac12x$ verir. Demek ki $2T(\Phi_s) = 2T(T(\Phi_l)) = \Phi_l$'dir.

2. $\Phi = \Phi_l \cup \Phi_s$ olsun. (R1) geçerlidir. Uzunluklar $1$ ve $\sqrt2$'dir ve bütün koordinatlar rasyoneldir. Demek ki $v$ ile $cv$, $\Phi$'de ise $c = \pm1$'dir ve (R2) geçerlidir.

$\alpha$ uzun olsun. $\varepsilon_i - \varepsilon_j$'nin yansıması iki koordinatın yerlerini değiştirir. $\varepsilon_i + \varepsilon_j$'ninki ise bunların yerlerini ve her iki işareti değiştirir. Demek ki $s_\alpha$, $\Phi_l$ ve $\Phi_s$'yi kendilerine gönderir. $\langle\beta, \alpha\rangle = (\beta, \alpha)$ eşleme sayısı, $\beta$'nın iki koordinatının bir toplamı ya da farkıdır, dolayısıyla $\beta \in \Phi$ için bir tam sayıdır.

$\alpha$ kısa olsun; o zaman $\alpha'$ uzun olmak üzere $\alpha = T(\alpha')$'dür. $T$ dönüşümü bütün iç çarpımları $\tfrac12$ ile çarpar. Demek ki $s_\alpha = T s_{\alpha'} T^{-1}$ ve $\langle\beta, \alpha\rangle = \langle T^{-1}(\beta), \alpha'\rangle$'dür. 1. madde gereğince $T^{-1}(\Phi_s) = \Phi_l$ ve $T^{-1}(\Phi_l) = 2\Phi_s$'dir. Birinci durum $\alpha'$'ye uygulanır. Demek ki eşleme sayıları tam sayıdır, $s_\alpha(\Phi_s) = T s_{\alpha'}(\Phi_l) = T(\Phi_l) = \Phi_s$ ve $s_\alpha(\Phi_l) = T s_{\alpha'}(2\Phi_s) = 2T(\Phi_s) = \Phi_l$'dir. Demek ki (R3) ve (R4) geçerlidir.

3. $\Phi_l$, $D_4$ kök sistemidir. İndirgenemezdir ve $\mathbb{R}^4$'ü gerer. $\Phi$, birbirine ortogonal ve boş olmayan iki parçanın birleşimi olsaydı $\Phi_l$ bunlardan birinin içinde olurdu. O zaman öteki parça $\mathbb{R}^4$'e ortogonal olurdu, ki bu olanaksızdır. Demek ki $\Phi$ indirgenemezdir, rankı $4$'tür ve $48$ kökü vardır. Rankı $4$ olan öteki tiplerin $20$, $32$, $32$ ve $24$ kökü vardır. Demek ki tip $F_4$'tür.
:::

::: solution exr:dynk-e8
1. $9 \cdot 8 = 72$ tane $\varepsilon_i - \varepsilon_j$ vektörü ve $2 \cdot \binom93 = 168$ tane öteki vektör vardır, dolayısıyla $240$ tane vardır. $M$, $c \in \mathbb{Z}$ ve $a \in \mathbb{Z}^9$ olmak üzere $E$'deki $ch + a$ vektörlerinin kümesi olsun. Toplama ve çıkarma altında kapalıdır. $M$'nin bir vektörünün koordinatlarının toplamı $0$'dır, dolayısıyla $\sum a_i = -3c$ ve $(h, a) = -c$'dir. Ayrıca $(h, h) = 1$'dir. $M$'deki $x = ch + a$ ve $y = dh + b$ için şunu elde ederiz:
$$ (x, y) = cd + c(h, b) + d(h, a) + (a, b) = cd - cd - cd + (a, b) = (a, b) - cd \in \mathbb{Z} . $$

Şimdi $(x, x) = 2$ olsun. $3h$'nin koordinatları tam sayı olduğundan $c \in \{0, 1, -1\}$ alabiliriz. $c = 0$ ise $x$'in koordinatları, toplamı $0$ olan tam sayılardır ve uzunluğunun karesi $2$'dir, dolayısıyla $x = \varepsilon_i - \varepsilon_j$'dir. $c = 1$ ise $\sum a_i^2 = 3$ ve $\sum a_i = -3$'tür. Demek ki $\sum(a_i^2 + a_i) = 0$'dır. Her terim $\geq 0$ bir tam sayıdır, dolayısıyla $a_i \in \{0, -1\}$'dir ve bunların tam olarak üçü $-1$'dir. Demek ki $x = h - \varepsilon_i - \varepsilon_j - \varepsilon_k$'dir. $c = -1$ için bunların negatiflerini elde ederiz. Demek ki $\Psi$, $(x, x) = 2$ olan bütün $x \in M$'lerin kümesidir.

Aksiyomlar, metinde $E_8$ için olduğu gibi çıkar. $\Psi$ sonludur, $E$'yi gerer ve $0$'ı içermez. Bütün vektörlerin uzunluğu aynıdır, dolayısıyla (R2) geçerlidir. $\langle\beta, \alpha\rangle = (\beta, \alpha) \in \mathbb{Z}$'dir. $s_\alpha(\beta) = \beta - (\beta, \alpha)\alpha$ vektörü $M$'dedir ve uzunluğu $\sqrt2$'dir, dolayısıyla $\Psi$'dedir.

2. $\gamma \in E$'nin koordinatları $i \leq 8$ için $\gamma_i = \tfrac53 - i$ ve $\gamma_9 = \tfrac{68}{3}$ olsun. Toplam $\tfrac{40}{3} - 36 + \tfrac{68}{3} = 0$'dır, dolayısıyla $(\gamma, h) = 0$'dır. $\Psi$ ile çarpımları işaret farkıyla hesaplarız.

- $i < j \leq 8$ için: $(\gamma, \varepsilon_i - \varepsilon_j) = j - i$.
- $i \leq 8$ için: $(\gamma, \varepsilon_9 - \varepsilon_i) = 21 + i$.
- $i < j < k \leq 8$ için: $(\gamma, h - \varepsilon_i - \varepsilon_j - \varepsilon_k) = i + j + k - 5 \geq 1$.
- $i < j \leq 8$ için: $(\gamma, h - \varepsilon_i - \varepsilon_j - \varepsilon_9) = i + j - 26 \leq -11$.

Hepsi tam sayıdır ve $0$ değildir. Yedi $\varepsilon_i - \varepsilon_{i+1}$ vektörünün değeri $1$'dir; $h - \varepsilon_1 - \varepsilon_2 - \varepsilon_3$'ünki de $1$'dir. @lem:dynk-base-test gereğince bu $8$ kök bir taban oluşturur. İlk yedisi tekli ayrıtlardan oluşan bir zincir oluşturur. Son kökün $\varepsilon_3 - \varepsilon_4$ ile çarpımı $-1$, öteki altısıyla çarpımı $0$'dır. Demek ki diyagram, ortasında zincirin üçüncü köşesi bulunan $T_{5,3,2}$'dir ve bu $E_8$'dir.

3. @prop:dynk-exceptional-roots önermesinin 2. maddesindeki sistemin, diyagramı aynı olan bir tabanı vardır. @thm:dynk-cartan-determines gereğince iki sistem izomorftur.
:::

::: solution exr:dynk-octonions
$x \times (y \times z) = (x \cdot z)y - (x \cdot y)z$ ve $u \cdot (x \times u') = -x \cdot (u \times u')$ kurallarını kullanırız. Ayrıca $3 \times 3$ türünden her $A$ matrisi için şunu kullanırız:
$$ A^\mathsf{T}(v \times v') + Av \times v' + v \times Av' = \operatorname{tr}(A)\,(v \times v') . $$
Buna iz kuralı deriz. Sol tarafın bir $v''$ vektörüyle çarpımı $\det(v, v', Av'') + \det(Av, v', v'') + \det(v, Av', v'')$'dür ve bu $\operatorname{tr}(A)\det(v, v', v'')$'dür.

*1. madde.* $X = (a, b, u, w)$, $X' = (a', b', u', w')$ ve $XX' = (P, Q, U, W)$ olsun.

$D_A$ için: $D_A(X)X' + XD_A(X')$'nün ilk iki bileşeni $Au \cdot w' - u \cdot A^\mathsf{T}w' = 0$ ve $-A^\mathsf{T}w \cdot u' + w \cdot Au' = 0$'dır. Üçüncüsü $A(au' + b'u) + A^\mathsf{T}w \times w' + w \times A^\mathsf{T}w'$'dür. $A^\mathsf{T}$ için iz kuralı ve $\operatorname{tr}(A) = 0$ gereğince bu $AU$'dur. Dördüncüsü aynı biçimde $-A^\mathsf{T}W$'dir.

$D_x$ için $D_x(X)X' + XD_x(X')$'yü hesaplarız.

- Birinci bileşen: $-(x \cdot w)a' + (a - b)x \cdot w' - a(x \cdot w') + u \cdot (x \times u')$. Bu, $-x \cdot (a'w + bw' + u \times u') = -x \cdot W$'dir. İkinci bileşen, benzer bir hesapla $x \cdot W$'dir.
- Üçüncü bileşen: $-(x \cdot w)u' + (a - b)b'x - (x \times u) \times w' + a(a' - b')x + (x \cdot w')u - w \times (x \times u')$. Burada $(x \times u) \times w' = (x \cdot w')u - (u \cdot w')x$ ve $w \times (x \times u') = (w \cdot u')x - (w \cdot x)u'$'dür. Geriye $(aa' - bb' + u \cdot w' - w \cdot u')x = (P - Q)x$ kalır.
- Dördüncü bileşen: $a'(x \times u) + (x \cdot w)w' + (a - b)(x \times u') - (x \cdot w')w + b(x \times u') + (a' - b')(u \times x)$. Bu, $x \times (au' + b'u) - \bigl((x \cdot w')w - (x \cdot w)w'\bigr) = x \times U$'dur.

Demek ki $D_x$ bir türetmedir. $\tau(a, b, u, w) = (b, a, -w, -u)$ dönüşümü, çarpımın formülüne bakınca görüldüğü gibi, $\mathbb{O}$'nun $\tau^2 = 1$ olan bir otomorfizmasıdır. $\tau D_y \tau = D^y$'dir. Demek ki $D^y$ de bir türetmedir.

*2. madde.* $D$ bir türetme olsun. $1 \cdot 1 = 1$'den $D(1) = 0$ elde ederiz. $D(p) = (\alpha, \beta, x, y)$ olsun. $p^2 = p$'den $D(p) = D(p)p + pD(p) = (\alpha, 0, 0, y) + (\alpha, 0, x, 0)$ elde ederiz. Demek ki $\alpha = \beta = 0$'dır. $D_x(p) = (0, 0, x, 0)$ ve $D^y(p) = (0, 0, 0, y)$ olduğundan $D' = D - D_x - D^y$ türetmesi için $D'(p) = 0$'dır, ayrıca $D'(m) = D'(1) - D'(p) = 0$'dır.

$(0, 0, u, 0)$ vektörleri, $pX = X$ ve $Xp = 0$ olan $X$'lerdir. Demek ki $D'$ bu uzayı kendisine gönderir ve bir $A$ matrisi için $D'(0, 0, u, 0) = (0, 0, Au, 0)$'dır. Aynı biçimde $D'(0, 0, 0, w) = (0, 0, 0, Bw)$'dir. $(0, 0, u, 0)$ ile $(0, 0, 0, w')$'nün çarpımı $(u \cdot w')p$'dir. Demek ki bütün $u, w'$ için $Au \cdot w' + u \cdot Bw' = 0$'dır ve $B = -A^\mathsf{T}$'dir. $(0, 0, u, 0)$ ile $(0, 0, u', 0)$'ın çarpımı $(0, 0, 0, u \times u')$'dür. Demek ki $-A^\mathsf{T}(u \times u') = Au \times u' + u \times Au'$'dür. İz kuralı gereğince $\operatorname{tr}(A) = 0$'dır. Demek ki $D' = D_A$'dır. $D_A + D_x + D^y = 0$ ise bunu $p$'ye uygular ve $x = y = 0$, sonra da $A = 0$ elde ederiz. Demek ki boyut $8 + 3 + 3 = 14$'tür.

*3. madde.* $\mathfrak{g} = \operatorname{Der}(\mathbb{O})$ olsun. 2. madde gereğince bir türetmeyi, $p$ üzerindeki değeri ve $(0, 0, u, 0)$ vektörleri üzerindeki etkisi belirler. Parantezleri bulmak için bunu kullanırız.

- $[D_A, D_{A'}] = D_{[A, A']}$. Demek ki $D_A$'lar $\mathfrak{sl}_3$'ün bir kopyasını oluşturur.
- $[D_A, D_x] = D_{Ax}$. İki taraf da $p$'yi $(0, 0, Ax, 0)$'a gönderir. $(0, 0, u, 0)$ üzerinde sol taraf dördüncü bileşende $-A^\mathsf{T}(x \times u) - x \times Au$ verir ve bu, iz kuralı gereğince $Ax \times u$'dur. $\tau D_A \tau = D_{-A^\mathsf{T}}$ olduğundan, $\tau$ ile $[D_A, D^y] = D^{-A^\mathsf{T}y}$ elde ederiz.
- $[D_x, D_{x'}]$, $p$'yi $(0, 0, 0, 2x \times x')$'ye gönderir. Demek ki bir $B$ için $D^{2x \times x'} + D_B$'dir.
- $B = (x \cdot y)I - 3xy^\mathsf{T}$ ile $[D_x, D^y] = D_B$. Bu, $p$'yi $0$'a gönderir. $(0, 0, u, 0)$ üzerinde üçüncü bileşende $-2(y \cdot u)x - y \times (x \times u) = (x \cdot y)u - 3(y \cdot u)x$ verir.

$H$, $A$'sı köşegen ve izi $0$ olan $D_A$'ların kümesi olsun ve $a_1, a_2, a_3$, $A$'nın köşegen elemanları olsun. O zaman $H$ değişmelidir ve boyutu $2$'dir. $D_{E_{ij}}$ üzerinde $a_i - a_j$ ile, $D_{e_i}$ üzerinde $a_i$ ile ve $D^{e_i}$ üzerinde $-a_i$ ile etki eder. $H$ üzerindeki bu $6 + 3 + 3 = 12$ fonksiyon $0$ değildir ve birbirinden farklıdır. Demek ki yalnızca $H$'nin elemanları $H$ ile değişmelidir. Demek ki $H$ maksimal bir toral alt cebirdir ve $\mathfrak{g}$, $H$ ile fonksiyonları farklı olan $12$ doğrunun toplamıdır.

$I \neq 0$ bir ideal olsun. $H$'nin ağırlık uzaylarının bir toplamıdır. Yalnızca $H$'nin elemanlarını içerseydi, $I$'daki bir $h \neq 0$ için bir fonksiyonun değeri $\lambda(h) \neq 0$ olurdu ve o fonksiyonun doğrusu $I$'nın içinde olurdu. Demek ki $I$, $12$ doğrudan birini içerir. $D_{E_{ij}}$'yi içeriyorsa $[D_{E_{ij}}, D_{e_j}] = D_{e_i}$'yi içerir. Bir $D_{e_i}$'yi içeriyorsa, $\mathfrak{sl}_3$'ün etkisi gereğince bütün $D_x$'leri içerir. O zaman bütün $x$ ve $y$'ler için $[D_x, D^y]$'yi içerir. $i \neq j$ olan $x = e_i$, $y = e_j$ için bu $-3D_{E_{ij}}$'dir; $i = j$ için ise $I_3$ birim matris ve $B = I_3 - 3E_{ii}$ olmak üzere $D_B$'dir. Bunlar $\mathfrak{sl}_3$'ün kopyasını gerer. Son olarak $[D_A, D^y] = D^{-A^\mathsf{T}y}$ bütün $D^y$'leri verir. Demek ki $I = \mathfrak{g}$'dir. $I$ bir $D^{e_i}$'yi içeriyorsa aynı akıl yürütme $\tau$'dan sonra uygulanır. Demek ki $\mathfrak{g}$ basittir. Rankı $2$'dir ve $12$ kökü vardır, dolayısıyla tipi $G_2$'dir. @thm:dynk-classification gereğince $\mathfrak{g}_2$'ye izomorftur.
:::

::: solution exr:dynk-gabriel
1. $K_1 = \ker f$ ve $K_2 = \ker(g \circ f)$ olsun. O zaman $K_1 \subseteq K_2$'dir. $K_2 = K_1 \oplus A$ ve $V_1 = K_2 \oplus B$ olan $A$ ve $B$'yi seçin. $f$ dönüşümü $A \oplus B$ üzerinde birebirdir ve $f(A) \subseteq \ker g$'dir. $b \in B$ ve $g(f(b)) = 0$ ise $b \in K_2$ ve $b = 0$'dır. Demek ki $g$, $f(B)$ üzerinde birebirdir ve $f(B) \cap \ker g = 0$'dır. $\ker g = f(A) \oplus C$ olan $C$'yi ve $V_2 = \ker g \oplus f(B) \oplus D$ olan $D$'yi seçin. O zaman $g$, $f(B) \oplus D$ üzerinde birebirdir. $V_3 = g(f(B)) \oplus g(D) \oplus F$ olan $F$'yi seçin. Demek ki temsil, şu altı temsilin direkt toplamıdır:
$$ \begin{gathered} K_1 \to 0 \to 0, \quad A \to f(A) \to 0, \quad B \to f(B) \to g(f(B)), \\ 0 \to C \to 0, \quad 0 \to D \to g(D), \quad 0 \to 0 \to F . \end{gathered} $$
Bunlarda, zorunlu olarak $0$ olmayan bütün dönüşümler izomorfizmadır. $K_1$, $A$, $B$, $C$, $D$ ya da $F$'nin bir tabanı, bunların her birini tablodaki tek bir temsilin kopyalarına ayırır.

2. Altı temsilin her birinde uzayların boyutu $0$ ya da $1$'dir. Bunlardan birinin iki temsilin direkt toplamı olduğunu varsayalım. O zaman uzayı $k$ olan her köşe, iki toplam teriminden birine aittir. Böyle iki köşe birleştirilmişse aralarındaki dönüşüm $0$ değildir, dolayısıyla ikisi de aynı toplam terimine aittir. Uzayı $k$ olan köşeler boşluksuz olarak birbirini izler. Demek ki hepsi aynı toplam terimine aittir ve öteki $0$'dır. $A_3$'ün pozitif kökleri, $i < j \leq 4$ için $\varepsilon_i - \varepsilon_j = \alpha_i + \dots + \alpha_{j-1}$'dir. Katsayıları altı boyut vektörüdür.

3. Şimdi $f \colon V_1 \to V_2$ ve $g \colon V_3 \to V_2$ olsun. $P = f(V_1)$, $Q = g(V_3)$ ve $J = P \cap Q$ koyalım. $P = J \oplus P'$, $Q = J \oplus Q'$ ve $V_2 = J \oplus P' \oplus Q' \oplus R$ olan $P'$, $Q'$ ve $R$'yi seçin. $V_1$ içinde $\ker f$'nin bir tümleyenini seçin. $f$ dönüşümü onu izomorfik olarak $J \oplus P'$'ye gönderir, dolayısıyla bu tümleyen, $f(A_1) = J$ ve $f(A_2) = P'$ olan $A_1 \oplus A_2$'dir. Aynı biçimde $g(B_1) = J$ ve $g(B_2) = Q'$ olmak üzere $V_3 = \ker g \oplus B_1 \oplus B_2$'dir. Demek ki temsil şunların toplamıdır:
$$ \begin{gathered} \ker f \to 0 \leftarrow 0, \quad 0 \to 0 \leftarrow \ker g, \quad 0 \to R \leftarrow 0, \\ A_2 \to P' \leftarrow 0, \quad 0 \to Q' \leftarrow B_2, \quad A_1 \to J \leftarrow B_1 . \end{gathered} $$
İki uzayın da $0$ olmadığı yerlerde bütün dönüşümler izomorfizmadır. Sonuncusunda $J$'nin bir tabanını ve onun $A_1$ ile $B_1$'deki ters görüntülerini alırız. Boyut vektörleri tablodakiler olan altı temsilin kopyalarını elde ederiz. 2. maddedeki akıl yürütme gereğince bunlar ayrışmazdır.
:::

::: solution exr:dynk-compute
Aramayı, bu bölümün Go paketinin `FiniteType` fonksiyonu yapar. Bir matrisi, yeni esas minörleri pozitif olduğunda tutar. `Connected` çizgenin bağlantılı olup olmadığını test eder, `Canonical` ise bir matrisin bütün yeniden sıralanışları için ortak bir biçim bulur. Sayılar $1, 5, 15, 88$ ve $1, 3, 3, 5$'tir.

Bir yeniden sıralama, ancak ve ancak diyagramın bir simetrisi ise aynı matrisi verir. Demek ki bir tipin matrislerinin sayısı, $n!$'in simetrilerin sayısına bölümüdür.

| Rank | Her tip için matrisler | Toplam |
| --- | --- | --- |
| $2$ | $A_2$: $2/2$, $B_2$: $2$, $G_2$: $2$ | $5$ |
| $3$ | $A_3$: $6/2$, $B_3$: $6$, $C_3$: $6$ | $15$ |
| $4$ | $A_4$: $24/2$, $B_4$: $24$, $C_4$: $24$, $D_4$: $24/6$, $F_4$: $24$ | $88$ |
:::

::: solution exr:dynk-lean
```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [CharZero R] [IsDomain R] [Finite ι]
    [AddCommGroup M] [Module R M] [AddCommGroup N] [Module R N]
    (P : RootPairing ι R M N) [P.EmbeddedG2] [P.IsIrreducible] :
    Nat.card ι = 12 :=
  RootPairing.EmbeddedG2.card_index_eq_twelve P
```

Kökler sonlu `ι` tipiyle numaralanmıştır, dolayısıyla `Nat.card ι` köklerin sayısıdır. İfade, eşleme sayılarından biri $-3$ olan indirgenemez bir kök sisteminin $12$ kökü olduğunu söyler. Sınıflandırma gereğince bu $G_2$'dir. Bizim ispatımızda bu, @thm:dynk-diagrams teoreminin 1. adımıdır: üç katlı bir ayrıta başka hiçbir ayrıt değmez.
:::
