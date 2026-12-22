---
title: Sonsuz Ramsey ve aritmetik diziler
source: content/D1-discrete-mathematics/14-ramsey/06-infinite-ramsey.md
source_hash: "2a827098"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar her önerme sonlu bir çizge ve $R(s, t)$ gibi bir sayı hakkındaydı. Ramsey teoreminin sonsuz sürümünde hiç sayı yoktur. İspatı sonlu sürümünkinden kısadır ve saymak yerine sonsuz güvercin yuvası ilkesini (@thm:pigeonhole-infinite) kullanır.

## Sonsuz teorem

$K_{\mathbb{N}}$, köşe kümesi $\mathbb{N}$ olan tam çizge olsun: herhangi iki doğal sayı bir ayrıtla birleştirilir. Ayrıtlarını kırmızı ve maviyle boyayın.

::: proposition prop:ramsey-infinite-pairs (İkililer için sonsuz Ramsey teoremi)
$K_{\mathbb{N}}$ çizgesinin ayrıtlarının iki renkle her boyaması için, $H$ elemanları arasındaki bütün ayrıtların aynı renkte olduğu sonsuz bir $H \subseteq \mathbb{N}$ kümesi vardır.
:::

::: proof
$v_1, v_2, \dots$ köşelerini, $c_1, c_2, \dots$ renklerini ve $X_0 \supseteq X_1 \supseteq X_2 \supseteq \cdots$ sonsuz kümelerini adım adım seçeriz. $X_0 = \mathbb{N}$ ile başlayın.

$i \ge 1$ adımında $X_{i-1}$ kümesi sonsuzdur. $v_i$, bu kümenin en küçük elemanı olsun. $X_{i-1} \setminus \{v_i\}$ kümesinin her elemanı $v_i$'ye kırmızı ya da mavi bir ayrıtla bağlıdır. Bu, sonsuz $X_{i-1} \setminus \{v_i\}$ kümesini iki parçaya ayırır, bu yüzden @thm:pigeonhole-infinite gereğince parçalardan biri sonsuzdur. $X_i$ sonsuz bir parça olsun ve $c_i$ onun rengi olsun.

Şimdi $i < j$ alın. O zaman $v_j \in X_{j-1} \subseteq X_i$ olur, dolayısıyla $\{v_i, v_j\}$ ayrıtı $c_i$ rengindedir. Bir ayrıtın rengi yalnızca önceki ucuna bağlıdır. $c_1, c_2, \dots$ dizisi iki değer alır, bu yüzden yine @thm:pigeonhole-infinite gereğince bir değer, örneğin kırmızı, sonsuz çoklukta $i$ için görülür. $H$, $c_i$ kırmızı olan $v_i$ köşelerinin kümesi olsun. $v_i$ köşeleri birbirinden farklıdır, bu yüzden $H$ sonsuzdur. $H$ içindeki her ayrıtın önceki ucu, $c_i$ kırmızı olan bir $v_i$ köşesidir, dolayısıyla ayrıt kırmızıdır.
:::

::: lean prop:ramsey-infinite-pairs
:::

@fig:infinite-ramsey ispatın ilk adımlarını gösteriyor. Seçilen her köşe, ayrımın sonsuz kalan tarafını alır ve o tarafın rengini üstlenir.

::: figure fig:infinite-ramsey {fig=d1-infinite-ramsey width=0.95}
İspatın ilk dört adımı: $0, \dots, 27$ sayılarının ikililerinin rastgele bir boyaması için, sonsuz parça yerine daha büyük parça alınmıştır. $v_i$ köşesi $X_{i-1}$ kümesinin en küçük elemanıdır ve $X_i$, $X_{i-1} \setminus \{v_i\}$ kümesinin $v_i$'ye tek bir $c_i$ renginde ayrıtlarla bağlı sonsuz parçasıdır. $v_i$ köşesinden, daha sonraki her köşeye giden ayrıt $c_i$ rengindedir, bu yüzden $c_i$ kırmızı olan köşeler kırmızı bir küme oluşturur.
:::

İspat, @prop:pig-infinite-monotone ispatıyla aynıdır; yalnızca iki sayının karşılaştırılması yerine genel bir boyama vardır. Bunu görmek için $i < j$ olan $\{i, j\}$ ikilisini $a_i < a_j$ ise kırmızıya, $a_i \ge a_j$ ise maviye boyayın. Kırmızı sonsuz bir küme kesin artan bir alt dizi verir, mavi olan ise artmayan bir alt dizi verir. Demek ki @prop:pig-infinite-monotone, @prop:ramsey-infinite-pairs önermesinin özel bir durumudur (@exr:ram-infinite-monotone).

::: remark rem:ram-infinite-to-finite (Sonsuzdan sonluya)
Sonsuz teorem sonlu olanı da verir, ama bir sınır vermez. Bir $s$ için her $n$ değerinde $K_n$ çizgesinin tek renkli $K_s$ içermeyen bir boyamasının var olduğunu varsayın. Bir kompaktlık argümanı bu boyamaları, tek renkli $K_s$ içermeyen tek bir $K_{\mathbb{N}}$ boyamasında birleştirir. Bu, @prop:ramsey-infinite-pairs ile çelişir. Bu argüman $R(s, s)$ için bir değer vermez. @thm:ramsey-upper-bound teoreminin doğrudan ispatı $4^{s-1}$ sınırını verir.
:::

Sonsuz teorem sonlu sayıda herhangi bir renkle de geçerlidir. İkililer yerine $\mathbb{N}$ kümesinin $k$ elemanlı alt kümelerinin boyamaları için de geçerlidir. Ramsey'nin 1930'da ispatladığı biçim budur [@ramsey1930].

## Van der Waerden teoremi

Schur teoremi $x$, $y$, $x + y$ sayılarını tek renkte bulur. Başka bir örüntü de aritmetik dizidir. *$k$ terimli aritmetik dizi*, $d \ge 1$ olmak üzere $\{a, a + d, \dots, a + (k - 1)d\}$ kümesidir. 1927'de B. L. van der Waerden aşağıdaki teoremi ispatladı [@waerden1927].

::: theorem thm:van-der-waerden (Van der Waerden teoremi)
Her $r \ge 1$ ve $k \ge 1$ için, $\{1, \dots, W(r, k)\}$ kümesinin $r$ renkle her boyamasında tek renkli $k$ terimli bir aritmetik dizi bulunmasını sağlayan bir $W(r, k)$ sayısı vardır.
:::

::: lean thm:van-der-waerden
:::

Teoremi burada ispatlamıyoruz. İspatı $k$ üzerinde bir tümevarım kullanır ve bu tümevarımda renk sayısı hızla büyür. Ondan çıkan sınırlar çok büyüktür [@graham1990]. En küçük durumu söylemek kolaydır.

::: example ex:ram-vdw (İki renk ve üç terim)
$1, \dots, 8$ sayılarının $R\,R\,B\,B\,R\,R\,B\,B$ boyamasında tek renkli 3 terimli dizi yoktur. Kırmızı sayılar $1, 2, 5, 6$'dır. Bir dizinin ilk iki terimi üçüncüyü belirler. Kırmızı sayı ikilileri $(1, 2) \to 3$, $(1, 5) \to 9$, $(1, 6) \to 11$, $(2, 5) \to 8$, $(2, 6) \to 10$ ve $(5, 6) \to 7$ verir ve $3, 7, 8, 9, 10, 11$ sayılarından hiçbiri kırmızı değildir. Mavi sayılar, kırmızı sayıların 2 fazlasıdır, bu yüzden onlarda da dizi yoktur. Böylece $W(2, 3) > 8$ olur. Aslında $W(2, 3) = 9$'dur (@exr:ram-vdw-9).
:::

Ramsey teoremi, Schur teoremi ve van der Waerden teoremi aynı biçimdedir. Her biri, sabit sayıda parçaya bölünen yeterince büyük bir yapıda, parçalardan birinin verilen bir örüntüyü içerdiğini söyler. Örüntü bir klik, $x + y = z$ denkleminin bir çözümü ya da bir dizidir. Ramsey teorisinin konusu budur [@graham1990].

::: check chk:ram-infinite
1. @prop:ramsey-infinite-pairs ispatında $X_{i-1}$ kümesi neden yalnızca boş olmayan değil, sonsuz olmalıdır?
2. $i + j$ çiftse $\{i, j\}$ doğal sayı ikilisini kırmızıya, tekse maviye boyayın. Sonsuz bir kırmızı küme bulun. Sonsuz bir mavi küme var mı?
3. $R\,R\,B\,B\,R\,R\,B\,B$ boyamasında mavi 3 terimli dizi olmadığını kontrol edin.
:::
