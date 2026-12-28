---
title: Eksik ayrışımlar
source: content/C3-numerical-linear-algebra/13-preconditioning/04-pcd-incomplete.md
source_hash: "6f759236"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 8 seyrek bir matrisi kesin olarak ayrıştırdı ve dolguyla iyi sıralamalar kullanarak savaştı. Eksik bir ayrışım ise kesinlikten vazgeçer. $L$ ve $U$'yu önceden belirlenmiş bir desen üzerinde hesaplar ve bu desenin dışına düşen her elemanı atar. Ortaya çıkan $M = L U$ uygulaması ucuzdur ve $A$'nın büyük olduğu yerlerde $A$'ya yakındır.

## Bir desen üzerinde ayrışım

::: definition def:pcd-ilu0 (Bir desen üzerinde eksik LU)
$\mathcal{S}$, köşegeni içeren bir $(i, j)$ konumları kümesi olsun. $A$'nın $\mathcal{S}$ üzerindeki **eksik LU ayrışımı** (incomplete LU factorization), $(i, j) \notin \mathcal{S}$ için $l_{ij} = u_{ij} = 0$ ve $(i, j) \in \mathcal{S}$ için $(L U)_{ij} = a_{ij}$ olan, birim alt üçgen bir $L$ ile üst üçgen bir $U$'dur. $\mathcal{S}$, köşegenle birlikte $A$'nın deseni olduğunda buna ILU(0) denir.
:::

::: lean def:pcd-ilu0
:::

Demek ki $A = L U - R$ olur ve kalan $R$, $\mathcal{S}$ üzerinde sıfırdır. $A$ ve $\mathcal{S}$ simetrikse ve ayrışım, $U$'nun pozitif bir $D$ köşegeniyle var olursa, tekliğe göre $U = D L^{\mathsf T}$ olur ve $M = (L D^{1/2})(L D^{1/2})^{\mathsf T}$ elde edilir. Bu ayrışıma **eksik Cholesky ayrışımı** (incomplete Cholesky factorization) denir; $A$'nın deseni için buna IC(0) denir. $A$'dan fazlasını saklamaz ve $M$ ile bir çözüm, bir ileri ve bir geriye doğru yerine koymadır.

Çarpanlar, $\mathcal{S}$ dışındaki her güncellemeyi atlayan Gauss yok etmesinden gelir. Aşağıdaki satır biçimi, IKJ sırası, $i + 1$. satıra başlamadan önce $L$ ve $U$'nun $i$. satırını bitirir.

::: algorithm alg:pcd-ic0 (IKJ sırasında IC(0) ve ILU(0))
1. $i = 2, \dots, n$ için:
2. | $(i, k) \in \mathcal{S}$ olan $k = 1, \dots, i - 1$ için, artan sırada:
3. | | $a_{ik} \leftarrow a_{ik} / a_{kk}$
4. | | $(i, j) \in \mathcal{S}$ olan $j = k + 1, \dots, n$ için: $\ a_{ij} \leftarrow a_{ij} - a_{ik} a_{kj}$
5. $L$, birim köşegenli kesin alt kısımdır, $U$ üst kısımdır
:::

Algoritmanın 4. satırındaki her güncelleme, $(L U)_{ij}$'nin bir $l_{ik} u_{kj}$ terimini çıkarır ve $(i, j) \in \mathcal{S}$ ile $u_{kj} \ne 0$ olan her terim çıkarılır. Böylece $\mathcal{S}$ üzerinde $(L U)_{ij} = a_{ij}$ olur. Model problemde $\mathcal{S}$'nin beş köşegeni vardır ve IC(0), @fig:pcd-opening içindeki resimde gösterilen sayıları verir.

Gustafsson'un değiştirilmiş eksik Cholesky ayrışımı atlanan güncellemeleri çöpe atmaz [@gustafsson1978].

::: algorithm alg:pcd-mic (Değiştirilmiş eksik Cholesky)
1. @alg:pcd-ic0 gibi, ama 4. satırda $u_{kj} \ne 0$ olan bütün $j > k$ için çalıştırın
2. | $(i, j) \in \mathcal{S}$ ise: $\ a_{ij} \leftarrow a_{ij} - a_{ik} a_{kj}$
3. | değilse: $\ a_{ii} \leftarrow a_{ii} - a_{ik} a_{kj}$
:::

Atılan her eleman artık kendi satırının köşegenine gider, bu yüzden $R$'nin her satırının toplamı sıfırdır ve birlerden oluşan $e$ vektörü için $L U e = A e$ olur. Buna **değiştirilmiş eksik Cholesky ayrışımı** (modified incomplete Cholesky), kısaca MIC denir. CG'yi yavaşlatan pürüzsüz özvektörler birkaç komşu noktada hemen hemen sabittir, bu yüzden sabitler üzerinde kesin olan bir çarpan onları iyi ele alır.

## M-matrisler için varlık

Genel bir simetrik pozitif tanımlı matris için bir pivot negatif olabilir. Şu matrisi alın:
$$ A = \begin{pmatrix} 3 & -2 & 0 & 2 \\ -2 & 3 & -2 & 0 \\ 0 & -2 & 3 & -2 \\ 2 & 0 & -2 & 3 \end{pmatrix} , $$ {#eq:pcd-breakdown}
özdeğerleri $3 \pm 2 \sqrt{2} > 0$'dır. IC(0), $(2, 4)$ ve $(4, 2)$ konumlarındaki $4/3$ dolgusunu atar ve pivotları $3$, $5/3$, $3/5$ ve $-5$'tir. Böylece $M = L U$ pozitif tanımlı değildir ve IC(0)'ın karekökü başarısız olur. Meijerink ve van der Vorst bunun olamayacağı sınıfı buldu [@meijerink1977].

::: theorem thm:pcd-meijerink (Meijerink ve van der Vorst) {lean="none: the proof is an induction over the steps of incomplete elimination with the M-matrix facts of thm:cit-m-matrix, which are also not stated"}
$A$ bir M-matris (@def:cit-m-matrix) olsun ve $\mathcal{S}$ köşegeni içersin. O zaman $A$'nın $\mathcal{S}$ üzerindeki eksik LU ayrışımı vardır, $u_{kk}$ pivotları pozitiftir ve $L$ ile $U$ M-matristir. Ayrıca $R \ge 0$ olmak üzere $A = L U - R$ bir düzenli parçalanıştır, dolayısıyla $\rho((L U)^{-1} R) < 1$ olur. $A$ simetrikse ve $\mathcal{S}$ simetrikse, $\mathcal{S}$ üzerinde IC vardır.
:::

::: proof
Bir Z-matrisle ilgili iki olgu @thm:cit-m-matrix teoreminin biçimlerinden gelir. Birincisi, $S$ bir M-matris olmak üzere $B \ge S$ olan bir Z-matris $B$ bir M-matristir. Gerçekten, $S x > 0$ olan bir $x > 0$ alın (3. biçim); o zaman $B x \ge S x > 0$ olur. İkincisi, bir M-matrisin Schur tümleyeni bir M-matristir. $S = \begin{pmatrix} a & u^{\mathsf T} \\ v & C \end{pmatrix}$ yazın, burada $a > 0$ ve $u, v \le 0$. $C - v u^{\mathsf T} / a$'nın köşegen dışı elemanları $C$'ninkilerden büyük değildir, dolayısıyla bu bir Z-matristir. Tersi, $S^{-1} \ge 0$'ın son bloğudur, bu yüzden 2. biçime göre bir M-matristir.

Şimdi sütun sütun yok edelim. Bu, @alg:pcd-ic0 ile aynı çarpanları verir, çünkü bir $(i, j)$ elemanı $\min(i, j)$ adımından önce kullanılmaz. $S_1 = A$ olsun. $k$. adımda mevcut Schur tümleyeni $S_k$ bir M-matristir. İlk satırının ve sütununun, konumları $\mathcal{S}$ dışında kalan elemanlarını sıfırlayın. Bunlar köşegen dışıdır ve sıfırdan büyük değildir, dolayısıyla sonuç $R_k \ge 0$ olmak üzere $\tilde{S}_k = S_k + R_k$ olur. Birinci olguya göre $\tilde{S}_k$ bir M-matristir, bu yüzden köşegeni pozitiftir. İlk satırı, $u_{kk} > 0$ pivotuyla $U$'nun $k$. satırıdır. İlk sütununun $u_{kk}$'ye bölünmüşü $L$'nin $k$. sütunudur. İkisi de köşegen dışında sıfırdan büyük değildir. O zaman $S_{k + 1}$, $\tilde{S}_k$'nin Schur tümleyenidir ve ikinci olguya göre bir M-matristir.

Böylece $L U = A + R$ olur, burada $R \ge 0$ matrisi $R_k$'leri toplar. Köşegeni pozitif olan üçgen bir Z-matris, $N \ge 0$ nilpotent olmak üzere $D(I - N)$ biçimindedir ve tersi $(I + N + \dots + N^{n - 1}) D^{-1}$ negatif değildir. Dolayısıyla $L^{-1}, U^{-1} \ge 0$ ve $(L U)^{-1} \ge 0$ olur. $A = L U - R$ parçalanışı düzenlidir ve $A^{-1} \ge 0$ olduğundan @thm:cit-regular-splitting gereğince $\rho((L U)^{-1} R) < 1$ çıkar. Simetrik durumda $D > 0$ olmak üzere $U = D L^{\mathsf T}$ olur.
:::

5 noktalı matris bir M-matristir (@prop:cit-five-point-m), dolayısıyla IC(0) ve bu matrisin her eksik ayrışımı vardır. @eq:pcd-breakdown eşitliğindeki matrisin $a_{14} = a_{41} = 2$ pozitif elemanları vardır, bu yüzden bir Z-matris değildir.

## Dolgu düzeyleri ve atma toleransları

Daha büyük bir desen, daha yüksek bir maliyetle daha iyi bir $M$ verir. $\mathcal{S}$'yi büyütmenin klasik yolu, her dolgu elemanının ne kadar dolaylı olduğunu sayar.

::: definition def:pcd-ilu-level (Dolgu düzeyi) {lean="none: a definition through the steps of elimination, written as an update rule in pseudocode"}
$\operatorname{lev}_{ij}$ **dolgu düzeyi** (level of fill) şöyle tanımlanır. $A$'nın sıfırdan farklı her elemanına ve her köşegen elemanına 0 düzeyini, diğer her konuma $\infty$ düzeyini verin. Yok etme $a_{ij}$'yi $a_{ik} a_{kj}$ ile güncellediğinde $\operatorname{lev}_{ij} \leftarrow \min(\operatorname{lev}_{ij}, \operatorname{lev}_{ik} + \operatorname{lev}_{kj} + 1)$ yapın. ILU($p$), düzeyi en çok $p$ olan konumları tutar.
:::

Düzey bir çizge uzaklığıdır. $A$'nın iki elemanından oluşan bir dolgu elemanının düzeyi 1'dir. Genel olarak $\operatorname{lev}_{ij}$, @thm:spm-fill-path anlamında $i$'den $j$'ye giden bir dolgu yolundaki en az iç köşe sayısıdır. Böylece ILU($p$), en çok $p$ iç köşesi olan dolgu yollarını tutar ve ILU($\infty$) kesin LU'dur. @fig:pcd-ilu-pattern, $8 \times 8$ ızgara için çarpanları gösterir. Birim köşegenle $L$'nin sıfırdan farklı eleman sayısı, kesin çarpandaki 519'a karşılık 0, 1 ve 2 düzeyleri için 176, 225 ve 267'dir. 0 düzeyi $A$'nın alt üçgenidir.

::: figure fig:pcd-ilu-pattern {fig=c3-pcd-ilu-pattern width=0.95}
$8 \times 8$ ızgaranın 5 noktalı matrisi için $L + U$ desenleri, $n = 64$: ILU(0), ILU(1), ILU(2) ve kesin çarpanlar. $L$'nin sıfırdan farklı eleman sayısı 176, 225, 267 ve 519'dur. 1. ve 2. düzeyler $L$'ye sırasıyla 7 ve 6 uzaklıklarında birer köşegen, $U$'ya da onun yansımasını ekler.
:::

Düzeyler yalnızca desene bakar, elemanların büyüklüğüne bakmaz. Köşegen baskınlıktan uzak matrislerde küçük elemanlar tutulup büyük elemanlar atılabilir. Eşik yöntemi ILUT büyüklüğe göre atar [@saad2003].

::: algorithm alg:pcd-ilu (ILU(0), ILU($p$) ve ILUT)
1. $i = 1, \dots, n$ için: $\ w \leftarrow A$'nın $i$. satırı ve ILUT için $\tau_i \leftarrow \tau \lVert a_i \rVert_2$
2. | $w_k \ne 0$ olan her $k < i$ için, artan sırada:
3. | | $w_k \leftarrow w_k / u_{kk}$; ILUT için $\lvert w_k \rvert < \tau_i$ ise $w_k \leftarrow 0$ yapın ve sonraki $k$'ye geçin
4. | | $j > k$ için $w_j \leftarrow w_j - w_k u_{kj}$; ILU($p$) yeni bir dolgu elemanını yalnızca düzeyi en çok $p$ ise tutar
5. | ILUT için $j \ne i$ ve $\lvert w_j \rvert < \tau_i$ olan her $w_j$'yi atın
6. | $L$'nin $i$. satırı $j < i$ için $w_j$'dir, $U$'nun $i$. satırı $j \ge i$ için $w_j$'dir
:::

Saad'ın ILUT'u her satırda ayrıca en çok belirli sayıda eleman tutar. Programımız yalnızca toleransı kullanır. @fig:pcd-ilut, @fig:pcd-flexible içindeki konveksiyon-difüzyon matrisi üzerinde sağdan ön koşullandırmayla GMRES çalıştırır. Dolgu oranı, $L$ ve $U$'nun saklanan elemanlarının $A$'nınkilere oranıdır. ILU(0), ILU(1) ve ILU(2) sırasıyla 15, 10 ve 9 adım ister. ILUT, $\tau = 3 \times 10^{-2}$ için 13 adımdan, dolgusu 4.47 olan $\tau = 10^{-4}$ için 4 adıma kadar gider. $\tau = 0.1$ için dolgu oranı yalnızca 0.205'tir ve 68 adım ister, yani ön koşullandırıcı olmadığındaki kadar.

::: figure fig:pcd-ilut {fig=c3-pcd-ilut width=0.85}
$10^{-8}$ doğruluğa kadar GMRES adımları, dolgu oranına karşı. ILU(0), ILU(1) ve ILU(2) 15, 10 ve 9 adım ister. $\tau$ değeri $3 \times 10^{-2}$'den $10^{-4}$'e giden ILUT ise 13, 13, 9, 6 ve 4 adım ister. Ön koşullandırıcı olmadan GMRES 68 adım ister.
:::

## Koşul sayısı nasıl büyür

@fig:pcd-kappa-h, $m = 7, 15, 31, 63$ için $m \times m$ ızgarada $\kappa(M^{-1} A)$ değerini gösterir. Ön koşullandırıcı olmadan $\kappa$, $h$ yarıya indiğinde $h^{-2}$ gibi yaklaşık 4 katına çıkar. IC(0) için oranlar 3.24, 3.76 ve 3.94'tür, yani IC(0) sabiti düşürür ve $h^{-2}$ mertebesini korur. MIC için oranlar yaklaşık 2'dir. $m = 63$ için $\kappa$ değerleri 1659.38, 147.53 ve 19.58'dir. Gustafsson, köşegenin küçük bir değişimi için $h^{-1}$ mertebesini ispatladı.

::: theorem thm:pcd-mic (Gustafsson) {lean="none: the statement has a constant independent of h over a family of grids and cites the proof in the literature, and the general case has a smooth coefficient that the text does not make precise"}
$A$ model problemin 5 noktalı matrisi ve $c > 0$ sabit olsun. $M$, $A + c h^{2} \operatorname{diag}(A)$'nın MIC ayrışımı olsun. O zaman $h$'den bağımsız bir $C$ ile $\kappa(M^{-1} A) \le C h^{-1}$ olur. Daha genel olarak bu, pürüzsüz bir $a > 0$ için $-\nabla \cdot (a \nabla u)$ ifadesinin 5 noktalı ayrıklaştırmaları için de geçerlidir [@gustafsson1978].
:::

Bunu ispatsız veriyoruz. Programımız $c = 0$ kullanır. Çalıştırmalarımızda bu da $h^{-1}$ mertebesini gösterir (@fig:pcd-kappa-h). @prop:cgm-steps gereğince $\kappa = O(h^{-1})$, IC(0) için $O(h^{-1})$ adıma karşılık $O(h^{-1/2})$ adım demektir.

::: figure fig:pcd-kappa-h {fig=c3-pcd-kappa-h width=0.85}
Model problem için ön koşullandırıcısız, IC(0), MIC ve $\omega_{\mathrm{opt}}$ değerinde SSOR durumlarında $\kappa(M^{-1} A)$, logaritmik ölçeklerde $1/h$'ye karşı. İlk ikisinin eğimi 2'ye, son ikisinin eğimi 1'e yakındır. $m = 63$ için değerler 1659.38, 147.53, 19.58 ve 16.20'dir.
:::

## C1'de eksik Cholesky {#sec:pcd-link-c1 link=C1}

C1, IC(0) ile model problemde karşılaştı (@fig:itm-preconditioning) ve köşegenini $\sqrt{2 + \sqrt{2}}$'ye giden bir indirgeme bağıntısıyla hesapladı. Bu pivotların pozitifliği, @thm:pcd-meijerink teoreminin 5 noktalı matris için özel durumudur. C1, $m = 64$ için 119 adıma karşılık 52 adım saydı. Burada $m = 63$ için 118'e karşılık 51 sayıyoruz. @thm:pcd-mic, C1'in, MIC'in mertebeyi iyileştirdiği yönündeki sözünü açıklar.

::: check chk:pcd-incomplete
1. $A$'nın iki elemanından oluşan bir dolgu elemanının düzeyi nedir?
2. MIC neden $L U e = A e$ eşitliğini korur?
3. @thm:pcd-meijerink neden @eq:pcd-breakdown eşitliğindeki matris için geçerli değildir?
:::
