---
title: Programlardan daha fazla fonksiyon var
source: content/F5-computability/01-register-machines/07-rgm-counting.md
source_hash: "4a132614"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Program, sonlu bir komut listesidir ve bir komut en çok iki sayıyla verilir. Bu yüzden programlar, her doğal sayıya bir tane düşecek biçimde listelenebilir. Buna karşılık $\mathbb{N}$'den $\mathbb{N}$'ye giden fonksiyonlar listelenemez. Bu kısım programları numaralandırır ve sonucu çıkarır: fonksiyonların çoğu hesaplanabilir değildir ve bir köşegen yöntemi bunlardan birini açıkça verir.

## Programları numaralandırmak

Her komuta bir numara verin:
$$ \#\mathrm{halt} = 0, \qquad \#\mathrm{inc}(r) = 2r + 1, \qquad \#\mathrm{dec}(r, k) = 2\pi(r, k) + 2. $$
Her sayı tek bir komutun numarasıdır: $0$ halt komutudur, $2r + 1$ biçimindeki tek sayı $\mathrm{inc}(r)$ komutudur, $c \ge 2$ olan çift sayı ise $\mathrm{dec}(\pi_1(\tfrac{c - 2}{2}), \pi_2(\tfrac{c - 2}{2}))$ komutudur, çünkü $\pi$ birebir örtendir. $I_1, \dots, I_n$ programının numarası, @thm:rgm-sequence-coding teoremindeki $\operatorname{code}(\# I_1, \dots, \# I_n)$ kodudur.

::: proposition prop:rgm-numbering (Programların numaralandırılması) {lean="none: the proof needs the sequence coding, which this library has not stated yet"}
Her $e$ doğal sayısı tek bir programın numarasıdır ve bu program $P_e$ ile yazılır. $e \mapsto P_e$ ve $P \mapsto$ (numarası) dönüşümleri algoritmalarla verilir.
:::

::: proof
Programlardan sayılara giden dönüşüm iki birebir örten fonksiyonun bileşkesidir: $\#$ ile komut listelerinden sayı listelerine, $\operatorname{code}$ ile sayı listelerinden sayılara. İkisi de @sec:rgm-coding kısmındaki algoritmalarla hesaplanır, tersleri de öyle.
:::

$P_e$ programının hesapladığı $k$ argümanlı $\varphi^{(k)}_{P_e}$ kısmi fonksiyonunu $\varphi^{(k)}_e$ ile, $\varphi^{(1)}_e$ fonksiyonunu ise $\varphi_e$ ile gösteririz. $e$ sayısı $\varphi_e$ fonksiyonunun bir *indisidir*. İlk programlar kısadır. $P_0$ boş programdır, $P_1$ programı $\mathrm{halt}$ komutundan oluşur, $P_2$ ise $\mathrm{inc}(0)$ komutudur ve $1$ sabitini hesaplar. $P_{22}$, $\mathrm{dec}(0, 1)$ komutudur, yani Loop programıdır. $P_{24}$ ise $\mathrm{dec}(1, 0), \mathrm{inc}(0)$ programıdır ve $x$'in işaretini hesaplar: $x = 0$ için $0$, $x > 0$ için $1$. Paketin `ProgramOf` ve `ProgramCode` fonksiyonları bu iki dönüşümü hesaplar.

## Fonksiyonların çoğu hesaplanabilir değildir

::: theorem thm:rgm-uncomputable-exists (Hesaplanabilir olmayan fonksiyonlar vardır)
1. $\mathbb{N} \rightharpoonup \mathbb{N}$ türünde sayılabilir çoklukta hesaplanabilir fonksiyon vardır, $\mathbb{N} \to \{ 0, 1 \}$ türünde ise sayılamaz çoklukta fonksiyon vardır. Dolayısıyla $\mathbb{N} \to \{ 0, 1 \}$ türünde hesaplanabilir olmayan bir fonksiyon vardır ve $\mathbb{N}$'nin karar verilebilir olmayan bir alt kümesi vardır.
2. $d \colon \mathbb{N} \to \{ 0, 1 \}$ fonksiyonu şöyle verilsin:
$$ d(e) = \begin{cases} 1 & \text{eğer } \varphi_e(e) \downarrow \text{ ve } \varphi_e(e) = 0, \\ 0 & \text{aksi hâlde} \end{cases} $$
Bu fonksiyon tamdır ve hesaplanabilir değildir. Dolayısıyla $\chi_D = d$ olan $D = \{ e : \varphi_e(e) \downarrow \text{ ve } \varphi_e(e) = 0 \}$ kümesi karar verilebilir değildir.
:::

::: proof
1. Bir argümanlı her hesaplanabilir fonksiyon bir $e$ için $\varphi_e$ biçimindedir. Bu yüzden $e \mapsto \varphi_e$ dönüşümü $\mathbb{N}$'den hesaplanabilir fonksiyonların kümesine örtendir, dolayısıyla hesaplanabilir fonksiyonlar sayılabilirdir. $\mathbb{N} \to \{ 0, 1 \}$ türündeki fonksiyonlar $\mathbb{N}$'nin alt kümelerinin gösterge fonksiyonlarıdır ve @thm:cantor-diagonal gereğince bunlar sayılamaz çoklukta vardır. Sayılabilir bir küme sayılamaz bir kümeyi kapsayamaz, dolayısıyla bu fonksiyonların bazıları hesaplanabilir değildir.
2. Her durum bir değer verdiği için $d$ tamdır. $e$ herhangi bir sayı olsun. $\varphi_e(e)$ tanımlıysa ve $0$'a eşitse $d(e) = 1 \neq \varphi_e(e)$ olur. Aksi hâlde $d(e) = 0$ olur, oysa $\varphi_e(e)$ ya tanımsızdır ya da $0$'dan farklıdır. Her iki durumda da $d$ ile $\varphi_e$, $e$ noktasında farklıdır, yani $d \neq \varphi_e$. $e$ herhangi bir sayı olduğu için $d$ hesaplanabilir değildir.
:::

::: lean thm:rgm-uncomputable-exists
:::

İkinci maddenin ispatı, F1'deki Cantor köşegen yöntemidir ve hesaplanabilir fonksiyonların $\varphi_0, \varphi_1, \varphi_2, \dots$ listesi üzerinde uygulanır. @fig:rgm-counting içindeki resim ilk satırları gösteriyor. $d(e)$ değeri, $e$ satırının köşegen hücresinden okunup değiştirilir. Böylece $d$, $e$ sütununda $e$ satırından farklı olur.

::: figure fig:rgm-counting {fig=f5-rgm-counting width=1.0}
$e = 0, \dots, 9$, $22$ ve $24$ için $P_e$ programları; $0$'dan $3$'e kadar olan girdilerdeki ve $e$ girdisindeki çıktılarıyla birlikte. Yukarı ok, çalışmanın hiç durmadığı anlamına gelir. $d$ köşegen fonksiyonu, $\varphi_e(e) = 0$ olan yerde $1$, başka yerde $0$ verir. Bu yüzden $d$, $e$ satırının fonksiyonundan $e$ girdisinde, yani gölgeli hücrede farklıdır.
:::

Bir program, $P_e$'yi $e$ üzerinde çalıştırarak neden $d$'yi hesaplayamaz? Çalıştırmayı başlatabilir ve çalışma duruyorsa cevabı okuyabilir. Çalışma durmuyorsa program sonsuza kadar bekler ve hiçbir zaman $0$ cevabını vermez. $d$'yi hesaplamak için çalışmanın durup durmadığını önceden bilmek gerekirdi. Bölüm 6, hiçbir programın bunu bilemeyeceğini ispatlar: $P_e$'nin $e$ üzerinde durduğu $e$ sayılarının kümesi de karar verilebilir değildir. Resim on iki satırı için karar verebildi, çünkü orada durmayan her çalışma bir konfigürasyonu tekrarlar ve resmin programı bunu fark eder. @sec:rgm-computable kısmı bu testin her çalışma için işe yaramadığını gösterdi.

Birinci madde ikinci maddeden daha fazlasını söyler: hesaplanabilir fonksiyonlar sayılamaz bir kümenin sayılabilir bir parçasıdır, yani kardinalite anlamında hemen hiçbir fonksiyon hesaplanabilir değildir. Ama birinci madde hiçbir fonksiyonu açıkça vermez, ikinci madde verir. Matematikçilerin karşılaştığı fonksiyonlar, örneğin bu bölümdeki toplamlar, çarpımlar ve asallar, kurallarla tanımlandıkları için hesaplanabilirdir. Bölüm 6 ve 7, bir programın durup durmadığı ya da iki programın aynı fonksiyonu hesaplayıp hesaplamadığı gibi doğal sorular arasında hesaplanabilir olmayan fonksiyonlar bulur.

::: check chk:rgm-counting
1. $3$, $4$ ve $8$ numaralı komutlar hangileridir?
2. $P_3$ ve $P_4$ nedir? Bir argümanlı hangi fonksiyonları hesaplarlar?
3. İkinci maddenin ispatı, $e \mapsto \varphi_e(e) + 1$ fonksiyonunun hesaplanabilir olmadığını neden göstermez? Bu fonksiyon nerede tanımsızdır?
:::
