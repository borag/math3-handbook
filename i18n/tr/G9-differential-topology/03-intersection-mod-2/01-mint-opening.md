---
title: Çift mi tek mi
source: content/G9-differential-topology/03-intersection-mod-2/01-mint-opening.md
source_hash: "d8160f19"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemdeki kesişme sayısı neden çifttir? Bu kısım, hiçbir teorinin gerekmediği çokgenler için cevap verir. Sonra simit üzerinde neyin ters gittiğini gösterir.

## Düzlemde iki çokgen

$P$ ve $Q$ düzlemde kapalı çokgenler olsun. Birinin hiçbir köşesinin diğerinin üzerinde olmadığını varsayalım. $P$ ve $Q$'nun köşeleri arasından iki farklı noktadan geçen hiçbir doğrunun üzerinde olmayan bir $\mathbf{o}$ noktası seçin. O zaman $Q$'nun hiçbir köşesi $\mathbf{o}$'dan $P$'nin bir köşesine giden bir doğru parçasının üzerinde değildir ve $\mathbf{o}$, $Q$ üzerinde değildir.

$\mathbf{p}_1, \dots, \mathbf{p}_m$, sırasıyla $P$'nin köşeleri olsun ve $T_i$, $\mathbf{o}\mathbf{p}_i\mathbf{p}_{i+1}$ üçgeni olsun; burada $\mathbf{p}_{m+1} = \mathbf{p}_1$. $Q$ boyunca bir kez yürüyün. $T_i$'nin sınırıyla her kesişmede üçgenin içine girer ya da dışına çıkarsınız ve başladığınız yerde bitirirsiniz. Demek ki $Q$, her $T_i$'nin sınırını çift sayıda keser. Şimdi bu sayıları bütün $i$'ler için toplayın. $Q$'nun bir $\mathbf{o}\mathbf{p}_i$ doğru parçasıyla kesişmesi iki kez sayılır, çünkü bu doğru parçası hem $T_{i-1}$'in hem de $T_i$'nin bir kenarıdır. $P$'nin bir kenarıyla kesişme bir kez sayılır. Demek ki $Q$'nun $P$ ile kesişme sayısı çifttir.

İspat $P$'yi üçgenlerle doldurur ve üçgenler üst üste binebilir. Bölümün fikri budur: doldurulabilen bir dönüşümün sayısı çifttir. @thm:mint-boundary bunu manifoldlar için ifade eder.

## Simit

$T^2 = \mathbb{R}^2/\mathbb{Z}^2$ simidi üzerinde $x = 0$ meridyeni ile $y = 0$ paraleli tek bir noktada kesişir ve orada transversaldirler. Demek ki paralel üçgenlerle doldurulamaz ve yukarıdaki gibi bir ispat başarısız olmak zorundadır. @fig:mint-opening (c) içinde paralel bükülmüştür ve meridyenle üç kesişmesi vardır. İki yeni kesişme, eğri meridyene değip onun içinden geçtiğinde bir çift olarak ortaya çıktı. Genel resim budur ve @thm:mint-homotopy bunu ispatlar: bir kesişme ancak ikinci bir kesişmeyle birlikte yok olabilir.

Demek ki parite çizime değil, yüzeye ve eğrilerin yüzeyin çevresini dolanma biçimine aittir. Sonraki kısım onu, $N$'ye bir dönüşümü olan kompakt bir $X$ manifoldu ve $N$'nin bir $Z$ altmanifoldu için tanımlar; koşul şudur:
$$ \dim X + \dim Z = \dim N . $$ {#eq:mint-dimensions}
O zaman transversal kesişimler noktalardır. Bir yüzeydeki iki eğrinin resmi, aynı eşitliği sağlayan başka durumları gizler. Kapalı bir eğri $\mathbb{R}^3$ içindeki bir yüzeyle noktalarda kesişir. İki yüzey, hiçbir çizimin onları gösteremediği $4$ boyutta noktalarda kesişir.

::: check chk:mint-opening
1. Düzlemde bir çember ile bir üçgenin beş kesişmesi var. Yanlış olan nedir?
2. Çokgenler için verilen ispatta düzlemin bir simit olmadığını nerede kullanıyoruz?
3. Simit üzerinde kapalı bir eğri $x = 0$ meridyenini, her zaman $x$'in arttığı yönde olmak üzere, üç kez kesiyor. Eğri simidin çevresini $x$ yönünde kaç kez dolanır? Meridyenden ayrılacak şekilde hareket ettirilebilir mi?
:::
