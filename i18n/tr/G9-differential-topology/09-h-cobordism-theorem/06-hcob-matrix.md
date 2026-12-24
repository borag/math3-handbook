---
title: Matris
source: content/G9-differential-topology/09-h-cobordism-theorem/06-hcob-matrix.md
source_hash: "0c563578"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İkinci sadeleşme teoremi matriste bir $\pm 1$ sayısı ister; satır için bir kulp, sütun için bir kulp vardır. Genel olarak sayılar daha büyüktür. Ama matris kulplara bağlıdır ve kaydırmalar onu değiştirir. Kaydırmalarla ne kadar ileri gidebiliriz?

## Her taban kulplardan gelir

$\lambda$-kulplar $h_1, \dots, h_c$ olsun. $h_i$'nin $h_j$ üzerinden $m = \pm 1$ işaretiyle kaydırılması, $C_\lambda$'nın $e_i$ taban elemanının yerine $e_i + m e_j$ koyar (@prop:hndl-slide). @fig:hcob-basis, $h_i$'nin yapıştırma küresinin öbürünün üzerinden nasıl geçtiğini gösterir. $h_i$'nin özünün yeni bir yönlendirmesi $e_i$'nin yerine $-e_i$ koyar. Bu iki hamleyle her tabana ulaşırız.

::: figure fig:hcob-basis {fig=g9-hcob-basis width=1.0}
Bir kaydırma tabanı değiştirir. (a) Bir seviyede iki kulbun $S_1$ ve $S_2$ yapıştırma küreleri. (b) Birincisi ikinci kulbun üzerinden geçer. Yeni $S_1'$ küresi, $S_2$'nin paralel bir kopyasına ince bir tüple birleştirilmiş $S_1$'dir. Homolojide sınıfı $[S_1] + [S_2]$'dir.
:::

::: lemma lem:hcob-elementary (Elemanter matrisler yeter) {lean="none: Mathlib has the reduction to a diagonal matrix by transvections for fields, not for the integers"}
$P$, determinantı $\pm 1$ olan tam sayı elemanlı bir $c \times c$ matris olsun. O zaman $P$, $i \neq j$ olmak üzere $I \pm E_{ji}$ matrislerinin ve $\det P = -1$ ise ayrıca bir elemanı $-1$, diğerlerinin hepsi $1$ olan bir köşegen matrisin çarpımıdır.
:::

::: proof
$P$'yi sağdan $I + m E_{ji}$ ile çarpmak, sütun $j$'nin $m$ katını sütun $i$'ye eklemek demektir. Böyle adımların $P$'yi, elemanları $1, \dots, 1, \det P$ olan bir köşegen matrise dönüştürdüğünü gösterelim. $I + m E_{ji}$ matrisinin tersi $I - m E_{ji}$ olduğundan bu, iddiayı ispatlar.

$c \geq 2$ olsun. İlk satıra bakın. Elemanlarından ikisi $0$'dan farklı olduğu sürece, mutlak değeri küçük olan sütunu öbüründen, büyük olan mutlak değer azalacak şekilde çıkarın ya da ona ekleyin. Bu işlem bir $g \neq 0$ elemanıyla sona erer. Bu eleman $\det P$'yi böler, dolayısıyla $g = \pm 1$. $g$ bir $j \neq 1$ sütunundaysa, sütun $j$'nin $g$ katını sütun $1$'e ekleyin. $g$ sütun $1$'deyse ve $g = -1$ ise, önce sütun $1$'i sütun $2$'den çıkarın, sonra sütun $2$'yi sütun $1$'e iki kez ekleyin. Her iki durumda da satırın ilk elemanı artık $1$'dir. Sütun $1$ ile satırın diğer elemanlarını sıfırlarız.

İlk satır $(1, 0, \dots, 0)$ olur. $2, \dots, c$ sütunları, ilk satır olmadan, determinantı aynı olan bir matris oluşturur. Tümevarımla, bu sütunlarla yapılan adımlar onu köşegen biçime getirir. Sonunda, ilk $1$'in altındaki elemanlar $0$ olana kadar $2, \dots, c$ sütunlarının katlarını sütun $1$'den çıkarırız.
:::

::: theorem thm:hcob-basis (Her taban kulplardan gelir) {lean="none: Mathlib has no handle decompositions"}
$W$, $\partial W = V \sqcup V'$ olan kompakt bir $n$-manifold olsun; burada $V$ bağlantılıdır ve boş değildir. $V$'ye göre, bütün indeksleri $2$ ile $n - 2$ arasında olan sıralı bir kulp ayrışımı alın. $\lambda$ bu indekslerden biri, $c$ $\lambda$-kulpların sayısı ve $P$, $\det P = \pm 1$ olan tam sayı elemanlı bir $c \times c$ matris olsun. O zaman $W$'nin $V$'ye göre, kulp sayıları aynı olan ve matrisleri
$$ D_\lambda' = D_\lambda P , \qquad D_{\lambda+1}' = P^{-1} D_{\lambda+1} , $$ {#eq:hcob-basis}
olan sıralı bir ayrışımı vardır ve diğer bütün matrisler aynıdır.
:::

::: proof
*Seviyeler bağlantılıdır.* $2 \leq \mu \leq n - 2$ olmak üzere $\mu$ indeksli bir kulp, bağlantılı bir $N$ seviyesine $S$ küresi boyunca yapıştırılmış olsun. $S$'nin $N$ içindeki koboyutu $n - \mu \geq 2$'dir. Dolayısıyla @prop:trnv-complement içindeki madde 1 gereğince $N \setminus S$ bağlantılıdır. @eq:hcob-complements gereğince bu küme $N' \setminus B$'ye difeomorftur. $B$ kuşak küresinin koboyutu $\mu \geq 2$'dir, dolayısıyla $N' \setminus B$, $N'$ içinde yoğundur ve $N'$ bağlantılıdır. $V$ bağlantılı olduğundan bütün seviyeler bağlantılıdır.

*Hamleler.* @prop:hndl-slide içindeki madde 3 gereğince, her $i \neq j$ ikilisi ve her $m$ işareti için $h_i$'nin $h_j$ üzerinden bir kaydırılması vardır. Madde 2 gereğince bu kaydırma matrisleri, $P$'nin yerinde $I + mE_{ji}$ olmak üzere, @eq:hcob-basis içindeki gibi değiştirir. $h_i$'nin özünün yeni bir yönlendirmesi, $D_\lambda$'nın $i$ sütununun ve $D_{\lambda+1}$'in $i$ satırının işaretini değiştirir. Bu, $i$ yerinde $-1$ olan köşegen matris için @eq:hcob-basis eşitliğidir.

*Çarpım.* $P = P_1 P_2 \cdots P_m$ çarpımını @lem:hcob-elementary içindeki gibi yazın ve hamleleri bu sırayla yapın. $D_\lambda$ matrisi $D_\lambda P_1 P_2 \cdots P_m = D_\lambda P$ olur, $D_{\lambda+1}$ ise $P_m^{-1} \cdots P_1^{-1} D_{\lambda+1} = P^{-1} D_{\lambda+1}$ olur.
:::

::: example ex:hcob-two-slides (İki kaydırma)
İki $\lambda$-kulp $g_1$, $g_2$ ile iki $(\lambda+1)$-kulp $h_1$, $h_2$ için $D_{\lambda+1}$ matrisi soldaki matris olsun:
$$ \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} . $$ {#eq:hcob-two-slides}
Önce $h_1$, $h_2$ üzerinden $-1$ işaretiyle kayar: sütun $1$, sütun $1$ eksi sütun $2$ olur. Sonra $h_2$, $h_1$ üzerinden $-1$ işaretiyle kayar. Artık $h_1$, $g_1$ üzerinden bir kez, $g_2$ üzerinden ise işaretleriyle sayıldığında toplam $0$ kez geçer.
:::

::: example ex:hcob-matrix-two ((2) matrisi)
$W$'nin bir $\lambda$-kulbu ve bir $(\lambda+1)$-kulbu olsun ve $D_{\lambda+1} = (2)$ olsun. Determinantı $\pm 1$ olan tam sayı elemanlı $1 \times 1$ matrisler $(1)$ ve $(-1)$'dir. Dolayısıyla yalnızca $(2)$ ve $(-2)$ elde ederiz. Önce standart çiftler eklemek işe yaramaz. Çünkü $D_{\lambda+1}$'in koçekirdeği $H_\lambda(W, V) = \mathbb{Z}/2$'dir ve $W$'nin hiçbir ayrışımı onu değiştiremez. Bir silindirin bağıl homolojisi $0$'dır, dolayısıyla $W$ bir silindir değildir.
:::

## İspatın sonu

Artık bütün parçalar hazır. @thm:hcob-h-cobordism sonucunun varsayımları şunlardır: $W$, $V$ ve $V'$ basit bağlantılıdır, $H_*(W, V) = 0$ ve $n \geq 6$.

::: proof (h-kobordizm teoreminin ispatı)
*Plan.* Kulplar indeks sırasıyla, aşağıdan başlayarak gider. Son iki indeks olan $n - 3$ ve $n - 2$, @thm:hcob-second-cancellation teoreminin kapsamı dışındadır. Bunlar için $W$'yi baş aşağı çeviririz. @fig:hcob-plan içindeki resme bakın.

*Adım 1. Orta kısım.* @prop:hcob-index-0-1 gereğince $V$'ye göre, bütün indeksleri $2$ ile $n - 2$ arasında olan sıralı bir ayrışım vardır. Matrisleri $D_\mu$ olsun. $H_*(W, V) = 0$ olduğundan, @thm:hndl-boundary-operator içindeki madde 3 gereğince $C$ kompleksi tamdır.

*Adım 2. Aşağıdan.* $\lambda$, $c_\lambda > 0$ olan en küçük indeks olsun ve $\lambda \leq n - 4$ olsun. $C_{\lambda-1} = 0$ ve $H_\lambda(C) = 0$ olduğundan $D_{\lambda+1} \colon C_{\lambda+1} \to C_\lambda$ dönüşümü örtendir. $C_\lambda$'nın her $e_\alpha$ taban elemanı için $D_{\lambda+1} b_\alpha = e_\alpha$ olan bir $b_\alpha$ elemanı seçin. $D_{\lambda+1}$'in çekirdeği, sonlu ranklı bir serbest Abel grubunun alt grubudur, dolayısıyla sonlu bir tabanı vardır. Bu taban, $b_\alpha$ elemanlarıyla birlikte $C_{\lambda+1}$'in bir tabanıdır: her $x$, $\sum_\alpha x_\alpha b_\alpha$ ile çekirdeğin bir elemanının toplamıdır; burada $D_{\lambda+1} x = \sum_\alpha x_\alpha e_\alpha$'dır ve bu ayrışım biriciktir. $P$, sütunları bu taban elemanları olan matris olsun. O zaman şu geçerlidir:
$$ D_{\lambda+1} P = \begin{pmatrix} I & 0 \end{pmatrix} . $$ {#eq:hcob-identity-block}
$\lambda + 1 \leq n - 3$ indeksi için @thm:hcob-basis gereğince $D_{\lambda+1}$'in bu biçimde olduğunu varsayabiliriz. Dolayısıyla ilk $(\lambda+1)$-kulp ile ilk $\lambda$-kulbun kesişim sayısı $1$'dir. $2 \leq \lambda$ ve $\lambda + 1 \leq n - 3$ olduğundan @thm:hcob-second-cancellation her ikisini de kaldırır. Yeni ayrışımda $D_{\lambda+1}$ matrisi farklı görünebilir, ama yeni kompleks yine tamdır. Bu yüzden adımı tekrarlarız ve $c_\lambda$ turdan sonra hiç $\lambda$-kulp kalmaz. Sonra bir sonraki indeksle devam ederiz.

*Adım 3. Yukarıdan.* Sonunda yalnızca $n - 3$ ve $n - 2$ indeksleri kalır. Kompleks tamdır, dolayısıyla $D_{n-2}$ bir izomorfizmadır. Ayrışımı baş aşağı çevirin. $V'$'ye göre yalnızca $2$ ve $3$ indeksli kulpları vardır. $W$ basit bağlantılı olduğundan yönlendirilebilirdir ($W$'nin içine uygulanan @prop:pdual-orientation-cover). @eq:hndl-dual-matrix gereğince $D_3^*$ matrisi, işaret farkıyla $D_{n-2}$'nin devriğidir, dolayısıyla o da bir izomorfizmadır. Şimdi $V'$ basit bağlantılıdır ve $2 \leq n - 4$'tür. Dolayısıyla Adım 2, $V$'nin yerinde $V'$ ile ve $\lambda = 2$ için geçerlidir. Bu adım $2$ indeksli bütün kulpları kaldırır. O zaman $D_3^*$, $0$ üzerine bir izomorfizmadır ve $3$ indeksli hiçbir kulp kalmamıştır.

*Adım 4. Silindir.* Kulpsuz bir ayrışım, $V'$ üzerinde $\Psi(x) = (x, 0)$ olan bir $\Psi \colon W \to V' \times [0, 1]$ difeomorfizmasıdır. Bu difeomorfizma $V$'yi $V' \times 1$'e bir $x \mapsto (\psi(x), 1)$ difeomorfizmasıyla götürür. Dolayısıyla $W \to V \times [0, 1]$, $\Psi^{-1}(y, t) \mapsto (\psi^{-1}(y), 1 - t)$, her $x \in V$ noktasını $(x, 0)$'a götüren bir difeomorfizmadır.
:::

$n = 6$ için indeksler $2$, $3$ ve $4$'tür. Adım 2, 2-kulpları aynı sayıda 3-kulpla birlikte kaldırır. Diğer 3-kulplar ve 4-kulplar, $V'$'den bakıldığında, $3$ ve $2$ indeksli kulplardır. Burada $\lambda + 1 = n - 3$'tür ve bu, izin verilen son durumdur. $n = 5$ için yalnızca $2$ ve $3$ indeksleri vardır ve $2 + 1 \leq n - 3$ yanlıştır.

::: check chk:hcob-matrix
1. $P$'nin yerindeki $\begin{pmatrix} 1 & 0 \\ -3 & 1 \end{pmatrix}$ matrisine hangi kulp hamlesi karşılık gelir?
2. İspatın Adım 2'sindeki $P$ matrisi neden $\mathbb{Z}$ üzerinde tersinirdir?
3. Adım 2'de, bir sadeleşmeden sonraki yeni matrisin $0$ ya da $1$ olmayan elemanları olabilir. Bu neden sorun değildir?
4. İspat, $V'$'nin basit bağlantılı olduğunu nerede kullanır?
:::
