---
title: Bir kelime geri gelene kadar geçen süre
source: content/P5-information-theory/06-universal-coding/07-lziv-recurrence.md
source_hash: "22d09bdc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1977 yönteminde öbek listesi yoktur [@zivlempel1977]. Sonraki kelimeyi zaten orada olan metinde arar ve onu bulduğu yere uzaklığı gönderir. Ne kadar geriye bakmamız gerekir? Seyrek bir kelime uzakta, sık bir kelime yakındadır. Demek ki uzaklık, hiçbir sayım olmadan bize olasılığı söyler.

## Kac lemması

Önce tek bir harfi izliyoruz. $X_1, X_2, \ldots$ durağan bir kaynak olsun ve $R$, $X_{1 + r} = X_1$ olan en küçük $r \ge 1$, böyle bir $r$ yoksa $\infty$ olsun.

::: theorem thm:lziv-kac (Kac lemması) {lean="none: not in Mathlib in this form"}
$X_1, X_2, \ldots$ durağan bir kaynak ve $\mathbb{P}(X_1 = a) > 0$ olsun. O zaman $\mathbb{P}(R = \infty \mid X_1 = a) = 0$ ve
$$ \mathbb{P}(X_1 = a) \, \mathbb{E}(R \mid X_1 = a) = \mathbb{P}(X_i = a \text{, en az bir yer için: } i \ge 1) \le 1 . $$ {#eq:lziv-kac}
olur. Kaynak ergodikse $\mathbb{E}(R \mid X_1 = a) = \frac1{\mathbb{P}(X_1 = a)}$ olur.
:::

::: proof
$u_0 = 1$ olsun ve $u_k$, ilk $k$ harften hiçbirinin $a$ olmaması olasılığı olsun. $k \ge 0$ için $X_1 = a$ ve $R > k$ olayı, $X_1 = a$ olduğunu ve sonraki $k$ harfin $a$ olmadığını söyler. $X_1$ üzerindeki koşul olmadan, sonraki $k$ harf için olan olayın olasılığı $u_k$'dir, çünkü kaynak durağandır. Olasılığı $u_{k+1}$ olan $X_1 \ne a$ durumunu çıkarın. Demek ki
$$ \mathbb{P}(X_1 = a, \, R > k) = u_k - u_{k+1} . $$ {#eq:lziv-kac-step}
olur. $u_k$ sayıları azalarak bir $u$ limitine gider, bu yüzden sağ taraf 0'a yakınsar. Bu, $\mathbb{P}(X_1 = a, R = \infty) = 0$ verir. Bir $R \ge 1$ tam sayısının beklenen değeri, kuyruklarının toplamıdır (@prop:tail-formula). Sağ tarafların $k$ üzerinden toplamı $u_0 - u = 1 - u$'dur ve $u$, $a$'nın hiçbir zaman gelmemesi olasılığıdır. Ergodik bir kaynakta $a$'nın sıklığı 1 olasılıkla pozitiftir, bu yüzden $u = 0$'dır.
:::

Lemma Kac'a aittir [@kac1947]. Ne bağımsızlık ne de bir zincir ister. Bu kadar basit olan yalnızca beklenen değerdir. $R$'nin dağılımı kaynağın belleğine bağlıdır.

::: example ex:lziv-kac (İki durumlu zincir)
@ex:aepr-chain içindeki, $\pi(1) = 0.2$ olan zinciri alın. Bir 1'den sonraki 1'e kadar geçen ortalama süre 5'tir. Sonraki harf 0.6 olasılıkla 1'dir, bu yüzden $\mathbb{P}(R = 1) = 0.6$'dır. Yoksa zincir 0 durumunda bekler ve $r \ge 2$ için $\mathbb{P}(R = r) = 0.4 \cdot 0.9^{r - 2} \cdot 0.1$ olur. Ortalama $0.6 + 0.4 \cdot (1 + 10) = 5$'tir. Olasılığı 0.2 olan bağımsız harfler için de ortalama 5'tir, ama orada $\mathbb{P}(R = 1) = 0.2$'dir. Zincirden gelen bir milyon harflik bir metinde 199 963 sürenin ortalaması 5.001'di. En uzunu 115'ti.
:::

## Tam sayılar için bir kod

Bir uzaklığı göndermek için, büyük ve küçük bütün $k \ge 1$ tam sayıları için bir koda ihtiyacımız vardır. $k$'nin $d$ ikili basamağı ve $d$'nin $e$ ikili basamağı olsun. $E(k)$ kelimesi $e - 1$ sıfırdan, sonra $d$'nin basamaklarından, sonra da $k$'nin her zaman 1 olan ilk basamağı dışındaki basamaklarından oluşur. Örneğin $1000 = 1111101000_2$'nin on basamağı, $10 = 1010_2$'nin dört basamağı vardır. Demek ki $E(1000)$; 000, 1010, 111101000'dır ve toplam 16 bittir.

::: proposition prop:lziv-integers (Elias kodu) {lean="none: not in Mathlib"}
$E(1), E(2), \ldots$ kelimeleri bir önek kodu oluşturur ve her $k \ge 1$ için $E(k)$'nin uzunluğu şudur:
$$ \lfloor \log k \rfloor + 2 \lfloor \log (\lfloor \log k \rfloor + 1) \rfloor + 1 \le \log k + 2 \log(1 + \log k) + 1 . $$ {#eq:lziv-integers}
:::

::: proof
Bir okuyucu ilk 1'e kadar olan sıfırları sayar. O zaman $e$'yi bilir, $d$'yi okur ve sonra $d - 1$ basamak okur. Demek ki kelimenin nerede bittiğini bilir ve hiçbir kelime bir başkasının öneki değildir. $d = \lfloor \log k \rfloor + 1$ ve $e = \lfloor \log d \rfloor + 1$'dir. Uzunluk $(e - 1) + e + (d - 1)$'dir.
:::

Bu, [@elias1975] içindeki kodlardan biridir. İlk bitler geri kalanın ne kadar uzun olduğunu söyler, bu yüzden $E(k)$ başka herhangi bir kelimenin önünde durabilir. Programda kodun tamamı dört satırdır.

```go file=examples/P5/universal/universal.go region=integer
// Integer returns the code word of the integer k >= 1.
func Integer(k int) string {
    digits := func(v int) string { return new(big.Int).SetInt64(int64(v)).Text(2) }
    d := digits(k)
    e := digits(len(d))
    return strings.Repeat("0", len(e)-1) + e + d[1:]
}
```

@exr:lziv-integers, bütün $k$'ler için $\log k + c$ bitlik bir kodun olanaksız olduğunu gösterir.

## Geçmişi gösteren işaretçiler

Kodlayıcı ile okuyucu $N$ harflik bir pencereyi, $X_1, \ldots, X_N$'yi paylaşır. Sonraki kelime $W = X_{N+1} \ldots X_{N+n}$'dir. $R$, $W$'nin $r$ yer önce de durduğu, yani $i = N + 1, \ldots, N + n$ için $X_{i - r} = X_i$ olan, $1 \le r \le N$ koşulunu sağlayan en küçük $r$ olsun. İki yer örtüşebilir: okuyucu harf harf kopyalar ve ihtiyaç duyduğu her harf zamanında oradadır. Böyle bir $r$ yoksa $R = N + 1$ koyun.

Kod kelimesi $E(R)$'dir. $R = N + 1$ ise ardından $n$ harf, $\lceil n \log m \rceil$ bitle gelir.

::: theorem thm:lziv-past (Pencereli kod) {lean="none: not in Mathlib"}
Kaynak durağan, entropi oranı $\overline H$ ve harf sayısı $m \ge 2$ olsun. Bütün $n, N \ge 1$ için bu kodun $L$ ortalama uzunluğu şunu sağlar:
$$ n \overline H \le L \le H(X^n) + 2 \log \big( 1 + H(X^n) \big) + 1 + \frac{m^n \lceil n \log m \rceil}{N + 1} . $$ {#eq:lziv-past}
Demek ki önce $N \to \infty$, sonra $n \to \infty$ olursa $\frac Ln \to \overline H$ olur.
:::

::: proof
*Üst sınır.* $p(w) = \mathbb{P}(X^n = w) > 0$ olan $n$ harfli bir $w$ kelimesini sabitleyin. $1, 2, \ldots$ yerlerinde başlayan $n$ harflik bloklar durağan bir kaynak oluşturur. $u_k$, $w$'nin ilk $k$ yerin hiçbirinde başlamaması olasılığı olsun. Zamanı geriye doğru okuruz. $0 \le k \le N$ için $W = w$, $R > k$ olayı, $w$'nin $N + 1$ yerinde başladığını ve ondan önceki $k$ yerde başlamadığını söyler. @eq:lziv-kac-step içindeki gibi
$$ \mathbb{P}(W = w, \, R > k) = u_k - u_{k+1} . $$
olur. Bunu $k = 0, \ldots, N$ için toplayın. Toplam en çok 1'dir, bu yüzden $p(w) \, \mathbb{E}(R \mid W = w) \le 1$ olur. Logaritma konkavdır, bu yüzden @thm:jensen gereğince
$$ \mathbb{E}(\log R \mid W = w) \le \log \mathbb{E}(R \mid W = w) \le \log \frac1{p(w)} . $$ {#eq:lziv-log-return}
olur. $w$ üzerinden ortalama $\mathbb{E} \log R \le H(X^n)$ verir. $t + 2 \log (1 + t) + 1$ fonksiyonu $t \ge 0$ için artar ve konkavdır. Demek ki @eq:lziv-integers ve Jensen eşitsizliği gereğince $E(R)$'nin ortalama uzunluğu en çok $H(X^n) + 2 \log(1 + H(X^n)) + 1$'dir.

$u_k - u_{k+1}$ sayıları $k$ ile artmaz, çünkü $R > k$ olayları küçülür. Toplamları en çok 1'dir, bu yüzden sonuncusu olan $\mathbb{P}(W = w, R > N)$ en çok $\frac1{N+1}$'dir. Bunu en çok $m^n$ kelime üzerinden toplayın. Demek ki harfler en çok $\frac{m^n}{N + 1}$ olasılıkla gönderilir.

*Alt sınır.* Pencerenin her değeri için kod kelimeleri, $W$ için bir önek kodudur. Pencerenin her değeri için @thm:srcd-entropy-bound ve ayrıca @thm:entr-chain-rule gereğince $L \ge H(W \mid X^N) = \sum_{i=1}^n H(X_{N+i} \mid X^{N+i-1})$ olur. @thm:aepr-rate-exists gereğince her terim en az $\overline H$'dir.

$N \to \infty$ için @eq:lziv-past eşitsizliğinin son terimi 0'a gider. $n$'ye bölün ve $\frac1n H(X^n) \to \overline H$ olduğunu kullanın.
:::

Burada kaynağın ergodik olması gerekmez. İspattaki pencerenin yaklaşık $m^n$ harfi vardır. Tipik bir kelime için $\log R$, $n \overline H$'ye yakındır, bu yüzden $2^{n \overline H}$'den çok harfli bir pencere çoğu kelimeyi bulur. Ergodik kaynaklar için daha fazlası doğrudur. $R_n$, metnin ilk $n$ harfi geri gelene kadar geçen süre olsun. O zaman $\frac1n \log R_n$, $\overline H$'ye olasılıkta [@wynerziv1989] ve 1 olasılıkla [@ornsteinweiss1993] yakınsar. @exr:lziv-return birinci önermeyi bağımsız harfler için ispatlar. @fig:lziv-return içinde bir madenî parayla yapılan bir test vardır.

::: figure fig:lziv-return {fig=p5-lziv-return panels=2 width=1.0}
Sol: @ex:lziv-kac içindeki zincirde bir 1'den sonraki 1'e kadar geçen sürenin dağılımı (sütunlar) ve bir milyon harflik bir metindeki göreli sıklıklar (noktalar). Sağ: olasılığı 0.1 olan bir madenî para ve 100 000 harflik bir pencere. Noktalar: $\frac1n \log R$'nin, uzunluğu $n$ olan 2000 kelime üzerinden ortalaması. Daireler: kodun harf başına bitleri. Kesikli çizgi 0.469 entropisidir.
:::

$n = 16$ için $\frac1n \log R$'nin ortalaması entropiden küçük olan 0.418'dir ve kodun tamamı harf başına 0.741 bit tutar. Farkın iki nedeni vardır. $E(R)$, $\log R$'den uzundur ve 2000 kelimenin 38'i bulunamamıştır. Gerçek bir program eşleşmenin uzunluğunu da gönderir ve sabit bir $n$ yerine en uzun eşleşmeyi kullanır.

::: check chk:lziv-recurrence
1. Durağan ergodik bir kaynakta $a$ harfinin olasılığı 0.01'dir. Bir $a$'dan sonraki $a$'ya kadar geçen ortalama süre nedir?
2. $E(1)$, $E(2)$, $E(3)$ ve $E(4)$ kod kelimelerini yazın.
3. Pencere 0000 ve sonraki kelime 0000'dır. $R$ nedir ve okuyucu onu nasıl çözer?
:::
