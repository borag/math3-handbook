---
title: Sayarak özdeşlikler
source: content/D1-discrete-mathematics/03-binomial/02-identities-by-counting.md
source_hash: "cf474488"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pascal üçgeni örüntülerle doludur ve @fig:pascal-identities içindeki resim bunlardan ikisini işaretler. Her satır iki uçtan da aynı okunur. Bir köşegen boyunca aşağı doğru alınan toplam, nerede durulursa durulsun, durulan yerin bir altındaki ve yanındaki elemana eşittir. Bu kısım bu örüntüleri ve bir tane daha, Vandermonde özdeşliğini, sayarak ispatlar.

::: figure fig:pascal-identities {fig=d1-pascal-identities width=0.95}
Pascal üçgeninin 0 ile 7 arasındaki satırları. (a) Simetri: her satır soldan ve sağdan aynı okunur, bu yüzden elemanlar kesikli eksene göre birbirinin ayna görüntüsüdür. (b) Hokey sopası: bir köşegen üzerindeki $1, 3, 6, 10, 15$ elemanlarının toplamı, köşegenin sonunun altındaki 35 elemanıdır: $\binom{2}{2} + \binom{3}{2} + \dots + \binom{6}{2} = \binom{7}{3}$.
:::

## Simetri ve soğurma

::: proposition prop:bin-symmetry (Simetri)
$0 \le k \le n$ için,
$$ \binom{n}{k} = \binom{n}{n-k} . $$
:::

::: proof
$A$, $n$ elemanlı bir küme olsun. $S \mapsto A \setminus S$ tümleyen fonksiyonu $k$ elemanlı bir alt kümeyi $(n-k)$ elemanlı bir alt kümeye gönderir. Bu fonksiyon kendisinin tersidir, bu yüzden iki aile arasında birebir örten bir fonksiyondur. @thm:choose-counts-subsets gereğince ailelerin üye sayıları $\binom{n}{k}$ ve $\binom{n}{n-k}$'dir.
:::

::: lean prop:bin-symmetry
:::

Bölüm 2, başkanı olan komiteleri iki yoldan saymış ve $k \binom{n}{k} = n \binom{n-1}{k-1}$ bulmuştu (@exr:sel-chair-identity). Bu özdeşliğe soğurma denir, çünkü $k$ çarpanı katsayının içine soğurulur. Bir sonraki kısımdaki $\sum_k k \binom{n}{k}$ gibi toplamlar için bu özdeşlik temel araçtır.

## Hokey sopası

::: theorem thm:hockey-stick (Hokey sopası)
$0 \le k \le n$ olan tam sayılar için,
$$ \sum_{j=k}^{n} \binom{j}{k} = \binom{k}{k} + \binom{k+1}{k} + \dots + \binom{n}{k} = \binom{n+1}{k+1} . $$
:::

::: proof
Sağ taraf, $[n+1]$ kümesinin $(k+1)$ elemanlı $S$ alt kümelerini sayar. Bunları en büyük elemanları $m$'ye göre sınıflandırın. $S$'nin $k + 1$ elemanı olduğu için $m$, $k + 1$ ile $n + 1$ arasındadır. En büyük eleman $m$ ise $S$'nin geri kalanı $[m - 1]$ kümesinin $k$ elemanlı bir alt kümesidir ve $[m-1]$ kümesinin her $k$ elemanlı $T$ alt kümesi, en büyük elemanı $m$ olan $T \cup \{m\}$ kümesini verir. Yani en büyük elemanı $m$ olan tam $\binom{m-1}{k}$ küme vardır. Toplama ilkesi şunu verir:
$$ \binom{n+1}{k+1} = \sum_{m=k+1}^{n+1} \binom{m-1}{k} = \sum_{j=k}^{n} \binom{j}{k} . $$
:::

::: lean thm:hockey-stick
:::

Ad, @fig:pascal-identities (b) içindeki elemanların biçiminden gelir: bir köşegen boyunca aşağı inen uzun bir sap ve sonunda kısa bir uç. $k = 1$ için teorem $1 + 2 + \dots + n = \binom{n+1}{2} = n(n+1)/2$ der; bu, F1 Bölüm 7'deki toplamdır ve burada yeni bir ispatı vardır: $[n+1]$ kümesinin en büyük elemanı $m$ olan 2 elemanlı bir alt kümesinde küçük eleman için $m - 1$ seçenek vardır. @thm:hockey-stick içindeki formüle **hokey sopası özdeşliği** (hockey stick identity) diyoruz.

::: example ex:bin-cannonballs (Bir gülle yığını)
Bir gülle yığınının $m$. katmanında, $m = 1, \dots, n$ için, $\binom{m+1}{2}$ güllelik bir üçgen vardır ve toplam $n$ katman bulunur. $k = 2$ ile @thm:hockey-stick gereğince yığında
$$ \binom{2}{2} + \binom{3}{2} + \dots + \binom{n+1}{2} = \binom{n+2}{3} = \frac{n(n+1)(n+2)}{6} $$
gülle vardır. 6 katmanlı bir yığında $\binom{8}{3} = 56$ gülle bulunur.
:::

$1^2 + 2^2 + \dots + n^2$ toplamı da aynı yolla çıkar. $j^2 = 2\binom{j}{2} + \binom{j}{1}$ yazın ve her parçaya hokey sopasını uygulayın: toplam $2\binom{n+1}{3} + \binom{n+1}{2} = \frac{n(n+1)(2n+1)}{6}$ olur. Aynı biçimde her $j^r$ kuvveti $\binom{j}{1}, \dots, \binom{j}{r}$ sayılarının bir doğrusal bileşimidir ve hokey sopası onu toplar. Bu bileşimlerin katsayıları Bölüm 8'deki Stirling sayılarıdır.

## Vandermonde özdeşliği

::: theorem thm:vandermonde (Vandermonde özdeşliği)
$m, n, k \ge 0$ olan tam sayılar için,
$$ \sum_{j=0}^{k} \binom{m}{j} \binom{n}{k-j} = \binom{m+n}{k} . $$ {#eq:bin-vandermonde}
:::

::: proof
Bir kulüpte $m$ kadın ve $n$ erkek, toplam $m + n$ üye vardır ve sağ taraf bu kulübün $k$ üyeli komitelerini sayar. Komiteleri içlerindeki kadın sayısı $j$'ye göre, 0'dan $k$'ye kadar sınıflandırın. $j$ kadınlı bir komite, kadınların $j$ elemanlı bir alt kümesi ile erkeklerin $(k-j)$ elemanlı bir alt kümesinden oluşur. İki seçim birbirinden bağımsızdır, bu yüzden çarpma ilkesi bu tür $\binom{m}{j}\binom{n}{k-j}$ komite verir. Toplama ilkesi sınıfları toplar. $j > m$ ya da $k - j > n$ olan terimler 0'dır, olması gerektiği gibi: böyle bir komite yoktur.
:::

::: lean thm:vandermonde
:::

@fig:vandermonde içindeki resim 4 kadın, 3 erkek ve 3 kişilik komiteler durumunu gösterir. @eq:bin-vandermonde eşitliğine **Vandermonde özdeşliği** (Vandermonde's identity) diyoruz; @exr:bin-vandermonde-two-ways alıştırması onu ikinci kez, cebirle ispatlar.

::: figure fig:vandermonde {fig=d1-vandermonde width=0.95}
$m = 4$, $n = 3$, $k = 3$ için Vandermonde özdeşliği. (a) 4 kadın ve 3 erkekten oluşan bir kulüp; 2 kadın ve 1 erkekten oluşan bir komite işaretlenmiştir. (b) 3 kişilik 35 komite, kadın sayısı $j$'ye göre sınıflandırılmış: $j = 0, 1, 2, 3$ için $\binom{4}{j}\binom{3}{3-j}$ değerleri $1, 12, 18, 4$'tür.
:::

Bilinmeye değer iki özel durum var. $n = 1$ ile özdeşlik Pascal kuralıdır: $\binom{m}{k} + \binom{m}{k-1} = \binom{m+1}{k}$. $m = n = k$ alınca ve $\binom{n}{n-j} = \binom{n}{j}$ simetrisiyle, özdeşlik $n$. satırın karelerinin toplamını verir:
$$ \sum_{j=0}^{n} \binom{n}{j}^2 = \binom{2n}{n} , $$ {#eq:bin-sum-squares}
örneğin $1 + 16 + 36 + 16 + 1 = 70 = \binom{8}{4}$. @exr:bin-sum-squares alıştırması kafes yollarıyla doğrudan bir ispat ister.

::: example ex:bin-paths-midline (Bir doğruyu kesen yollar)
$(0,0)$ noktasından $(m, n)$ noktasına giden her kafes yolu, $x + y = k$ doğrusunu $k$ adım sonra tek bir $(j, k - j)$ noktasında keser. @prop:sel-lattice-paths gereğince yol bu noktaya $\binom{k}{j}$ yolla ulaşır ve $\binom{m+n-k}{m-j}$ yolla devam eder. Böylece $\sum_j \binom{k}{j}\binom{m+n-k}{m-j} = \binom{m+n}{m}$ olur; bu, başka harflerle yine Vandermonde özdeşliğidir.
:::

::: check chk:bin-counting
1. $\binom{3}{3} + \binom{4}{3} + \binom{5}{3} + \binom{6}{3}$ toplamını hokey sopasıyla hesaplayın ve toplayarak kontrol edin.
2. Bir dükkânda 5 çeşit çay ve 4 çeşit kahve var. 3 farklı içecek kaç yolla seçilebilir? Cevabı çay sayısına göre bir toplam olarak yazın.
3. Simetri gereğince Pascal üçgeninin hangi elemanı $\binom{12}{9}$'a eşittir?
:::
