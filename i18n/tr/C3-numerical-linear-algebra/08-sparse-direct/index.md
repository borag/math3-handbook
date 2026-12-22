---
title: Seyrek matrisler ve doğrudan yöntemler
source: content/C3-numerical-linear-algebra/08-sparse-direct/index.md
source_hash: "82106a68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$100 \times 100$ noktalı bir ızgara üzerindeki 5 noktalı ayrık Laplasyenin $n = 10\,000$ satırı vardır, ama $10^{8}$ elemanının yalnızca 49 600 tanesi sıfır değildir. Yoğun bir dizi olarak 800 megabayt yer kaplar, sıfır olmayan elemanlarıyla saklandığında ise bir megabaytın altında kalır. Doğal sıradaki Cholesky çarpanında 1 000 099 sıfır olmayan eleman vardır; aynı bilinmeyenlerin başka bir sıralamasında 221 032 tane vardır. @fig:spm-opening içindeki resim, bu etkiyi $10 \times 10$ boyutlu ızgara üzerinde gösterir.

::: figure fig:spm-opening {fig=c3-spm-opening width=0.9}
$10 \times 10$ ızgaranın doğal sıradaki 5 noktalı matrisi, $n = 100$. (a) Matrisin 460 sıfır olmayan elemanı vardır, her biri bir nokta ile gösterilir. (b) Cholesky çarpanı $L$'nin alt üçgeninde 1009 sıfır olmayan eleman vardır. Bunlar $A$'nın alt üçgenindeki 280 eleman (siyah) ve bandı dolduran 729 yeni elemandır (vurgulu).
:::

C1, dolgu kavramını tanımladı ve bir bilinmeyeni yok etmenin, onun komşularını matrisin çizgesinde birleştirdiğini gösterdi. Burada bunu bir teoriye ve programlara dönüştürüyoruz. Dolgu yolu teoremi, hiçbir sayı hesaplanmadan önce çarpanın sıfır olmayan elemanlarını verir. Yok etme ağacı her satırın desenini, her sütunun sayısını ve paralel işin sırasını verir. Sonra dört sıralamayı karşılaştırırız: bant sıralaması, ters Cuthill-McKee, en küçük derece ve iç içe bölme. Izgarada iç içe bölme, bir sabit çarpan farkıyla, herhangi bir sıralamanın verebileceği en az işi verir.

Teori, Cholesky'nin pivotlamaya ihtiyaç duymadığı ve sıralamanın önceden seçilebildiği simetrik pozitif tanımlı matrisler içindir. Programlar `examples/C3/sparse/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir seyrek matrisi koordinat, sıkıştırılmış seyrek satır ve sıkıştırılmış seyrek sütun biçiminde saklamak ve onu bir vektörle çarpmak;
- bir Cholesky çarpanının sıfır olmayan elemanlarını matrisin çizgesinden bulmak;
- yok etme ağacını kurmak ve onu sembolik ayrışım ile paralel iş için kullanmak;
- bir matrisi ters Cuthill-McKee, en küçük derece ve iç içe bölme ile sıralamak, dolguyu ve işi karşılaştırmak;
- iç içe bölmenin $k \times k$ ızgarayı $O(k^{2} \log k)$ sıfır olmayan eleman ve $O(k^{3})$ flop ile ayrıştırdığını ispatlamak;
- süperdüğümlerin, çok cepheli yöntemin ve eşik pivotlamanın bir seyrek çözücüye ne kattığını söylemek.

## Ön koşullar

C1'den: [[sparse-matrix|seyrek matris]] (@sec:dls-sparse), [[fill-in|dolgu]] (@def:dls-fill-in), çizge üzerinde yok etme (@prop:dls-graph-elimination), [[band-matrix|bant matrisler]] (@def:dls-band, @prop:dls-band-lu), [[cholesky-factorization|Cholesky ayrışımı]] ve [[discrete-laplacian|ayrık Laplasyen]] (@def:itm-discrete-laplacian). A1'den: [[adjacency-matrix|komşuluk matrisi]] (@def:adjacency-matrix) ve [[graph-laplacian|çizge Laplasyeni]] (@def:graph-laplacian). Köşe, ayrıt, yol ve ağaç sözcüklerini kullandığımız yerde açıklarız; son kısım bunları D1'e bağlar.
