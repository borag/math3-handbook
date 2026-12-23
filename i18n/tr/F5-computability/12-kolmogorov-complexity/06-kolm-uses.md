---
title: Kullanım alanları
source: content/F5-computability/12-kolmogorov-complexity/06-kolm-uses.md
source_hash: "49fcee69"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ispat, sıkıştırılamaz bir dizgi seçip ondan kurulan bir nesnenin dizginin kısa bir betimlemesini vereceğini gösterebilir. Buna *sıkıştırılamazlık yöntemi* denir [@li2019].

## Sonsuz çoklukta asal

::: proposition prop:kolm-primes (Sonsuz çoklukta asal)
Sonsuz çoklukta asal sayı vardır.
:::

::: proof
$p_1, \dots, p_k$ bütün asallar olsun. $p_i \ge 2$ olduğundan her $n \ge 1$ sayısı, $e_i \le \log_2 n$ olmak üzere $p_1^{e_1} \cdots p_k^{e_k}$ biçimindedir. $k$'yi ve $p_i$'leri bilen $M$ makinesi $\hat{e}_1 \cdots \hat{e}_k$ dizgisini okusun ve $\mathrm{str}(p_1^{e_1} \cdots p_k^{e_k})$ dizgisini yazdırsın. Her $\hat{e}_i$ dizgisinin uzunluğu en çok $2 \log_2(\log_2 n + 1) + 1$'dir. Şimdi $x$, uzunluğu $m \ge 1$ olan sıkıştırılamaz bir dizgi ve $n = \mathrm{num}(x)$ olsun; böylece $1 \le n < 2^{m + 1}$ olur. @thm:kolm-invariance gereğince $m \le C(x) \le k(2 \log_2(m + 2) + 1) + c_M$ olur, bu da yeterince büyük $m$ için bozulur.
:::

::: lean prop:kolm-primes
:::

## Tek şeritte palindromlar

Bölüm 2'deki Pal makinesi, uzunluğu $n$ olan bir palindromda $\frac{(n + 1)(n + 2)}{2} + 1$ adım atar (@prop:turm-palindromes). İki şeritli bir makineye yalnızca $O(n)$ adım yeter. Hennie, tek şeridin $n^2$ mertebesinde adıma mal olduğunu ispatladı [@hennie1965]. Biz [@li2019] içindeki, sıkıştırılamaz bir dizgi kullanan ispatı izliyoruz.

Hücreleri tam sayılarla numaralandırın ve girdiyi $0, \dots, m - 1$ hücrelerine koyun. $b$ sınırı, $b - 1$ ile $b$ hücreleri arasında yer alır. Bir çalışmanın $b$ sınırındaki *geçiş dizisi*, makinenin kafası $b$'yi geçerken girdiği durumların sırayla listesidir. Her adım kafayı hareket ettirir, bu yüzden her adım bir sınırı geçer ve adım sayısı bütün geçiş dizilerinin uzunluklarının toplamıdır. `Crossings` bunları hesaplar.

İki çalışmanın $b$'de aynı geçiş dizisine sahip olduğunu varsayın. Birinci girdinin sol kısmı ile ikinci girdinin sağ kısmının art arda gelmesinden oluşan girdide makine, $b$'nin solunda birinci çalışma gibi, sağında ikinci çalışma gibi çalışır. Buna *kes ve yapıştır* adımı denir.

::: theorem thm:kolm-palindromes (Palindromlar tek şeritte karesel zaman ister) {lean="none: the proof uses crossing sequences of one tape machines, and it is long"}
$M$, durum kümesi $Q$ olan tek şeritli bir Turing makinesi (@def:turm-machine) olsun. $M$, Pal gibi, $\{ 0, 1 \}$ üzerindeki her kelimede dursun ve durduğunda kafanın altında palindromlarda $1$, öteki kelimelerde $0$ bulunsun. $2^k \ge |Q|$ olacak şekilde bir $k \ge 1$ alın. Öyle bir $c$ sabiti vardır ki her $n \ge 1$ için uzunluğu $4n$ olan bir palindrom üzerinde $M$ en az
$$ \frac{(2n + 1) \bigl( n - 2 \log_2(n + 1) - 2 \log_2(3n + 1) - c \bigr)}{k} $$
adım atar.
:::

::: proof
Uzunluğu $n$ olan bir $x$ dizgisi için $w_x = x \, 0^{2n} \, x^R$ olsun; burada $x^R$, $x$'in tersten yazılışıdır. $S_b(x)$, $M$'nin $w_x$ üzerindeki $b$ sınırındaki geçiş dizisi olsun. $n \le b \le 3n$ ve $y \ne x$ ise $S_b(y) \ne S_b(x)$ olur. Aksi hâlde $b$'de kes ve yapıştır, $x \, 0^{2n} \, y^R$ üzerinde, iki çalışmadan biri gibi biten, yani kafanın altında $1$ ile biten bir çalışma verir. Ama bu kelime bir palindrom değildir.

Demek ki $S = S_b(x)$ için, uzunluğu $n$ olan ve $S_b(x) = S$ koşulunu sağlayan tek dizgi $x$'tir. $M$'yi bilen bir $M_1$ makinesi $\hat{n}$'yi, $\hat{b}$'yi ve $S$'nin durumlarının $k$ bitlik kodlarını okuyabilir. Uzunluğu $n$ olan her $y$ için $w_y$ üzerinde $M$'yi çalıştırır ve $S_b(y) = S$ olan $y$'yi yazdırır. $c_1$, $M_1$ için @thm:kolm-invariance içindeki sabit olmak üzere şu eşitsizlik geçerlidir:
$$ C(x) \le 2 \log_2(n + 1) + 2 \log_2(3n + 1) + 2 + k |S_b(x)| + c_1 . $$
Şimdi $x$ sıkıştırılamaz olsun ve $b$, $S_b(x)$ en kısa olacak şekilde $n, \dots, 3n$ aralığından seçilsin. $w_x$ üzerindeki çalışma bu $2n + 1$ sınırın her birini en az $|S_b(x)|$ kez geçer. $C(x) \ge n$ ve $c = c_1 + 2$ ile bu, sınırı verir.
:::

Sınır, Pal'in çalışma süresi gibi $n^2$ mertebesindedir; dolayısıyla Pal, tek şeritte bir sabit çarpan farkıyla en iyisidir. @fig:kolm-crossing içindeki resim, Pal'in $w_{011}$ üzerindeki geçiş dizilerini gösterir.

::: figure fig:kolm-crossing {fig=f5-kolm-crossing width=1.0}
Solda: Pal'in $w_{011} = 011000000110$ üzerindeki çalışması; $92$ adımın her biri için bir satır ve kafanın yolu. Sağda: `Crossings` ile bulunan, $0, \dots, 12$ sınırlarının her birindeki geçiş dizisinin uzunluğu. Ortadaki $6$ sınırı $15$ kez geçilir ve $3$'ten $9$'a kadar olan bölgede en kısa dizi $7$ durumludur.
:::

## Uygulamada sıkıştırma

Bir açıcı $z$ baytlarını $x$ dizgisine dönüştürürse $C(x) \le 8 |z| + c$ olur; burada $c$, açıcıya ve $U$'ya bağlıdır. Uzunluğu $8192$ olan dizgilerde `compress/flate`, örüntüyü $14$ bayta, $\pi$'nin basamaklarını ve yazı tura sonuçlarını ise ikisini de $1034$ bayta sıkıştırır. Çoğu dizgi için bu, @thm:kolm-incompressible gereğince $C$'ye yakındır. $\pi$ için ise çok uzaktır: $p \mapsto \mathrm{PiBits}(\mathrm{num}(p))$ makinesi ilk $n$ bit için $C \le \log_2(n + 1) + c$ verir. Bir sıkıştırıcı yalnızca içine yerleştirilmiş örüntüleri bulur.

Bölüm 13, durma problemini polinom denklemleri hakkında bir soruya dönüştürür. Bölüm 14, hesaplamaları süreleriyle ölçer ve palindromlar için bulunan sınır orada tek şeridin bir karesel maliyete yol açabildiğini gösterir. $K$ ve $\Omega$'dan başlayan rastgele diziler teorisi F21'in konusudur.

::: check chk:kolm-uses
1. @prop:kolm-primes ispatında $e_i$ üslerinin kısa olması neden yeterlidir?
2. @thm:kolm-palindromes ispatında $b$ neden $n$ ile $3n$ arasında olmalıdır?
3. Bir sıkıştırıcı hiç $C(x)$ için bir alt sınır ispatlayabilir mi?
:::
