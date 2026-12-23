---
title: Yönlü çizgeler ve turnuvalar
source: content/D3-graph-theory/09-directed-graphs/index.md
source_hash: "0e9e88f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Beş takım bir lig usulü turnuva oynuyor: her takım çifti bir kez karşılaşır ve ikisinden biri kazanır. Kazanandan kaybedene bir ok çizerseniz @fig:dig-opening içindeki gibi bir turnuva elde edersiniz. En iyi takım hangisidir? En çok galibiyeti olan takım herkesi yenmiş olmayabilir. Ama her başka takımı ya doğrudan yener ya da o takımı yenen bir takımı yener. Böyle bir takıma kral denir ve her turnuvada bir kral vardır.

::: figure fig:dig-opening {fig=d3-dig-opening width=0.42}
Beş takımın lig usulü turnuvası. Ok, kazanandan kaybedene gider. $a$ takımı üç maç kazanır ve bir kraldır: her başka takıma en çok iki ok boyunca ulaşır. $e$ takımı yalnızca bir maç kazanır.
:::

Bölüm 1 yönlü çizgeleri tanımladı ve ayrık yolları bulmak için kullandı. Bu bölüm onları kendi başlarına inceler. Yönlü döngüsü olmayan bir yönlü çizgenin, bütün yaylarının ileri gittiği doğrusal bir sırası vardır. Genel bir yönlü çizge güçlü bileşenlere ayrılır ve bu bileşenler yönlü döngüsü olmayan bir yönlü çizge oluşturur. Turnuvalarda Hamilton yolları vardır; $n$ köşeli güçlü bir turnuvada ise her köşe, 3'ten $n$'ye kadar her uzunlukta yönlü döngülerin üzerindedir. Landau, hangi galibiyet dizilerinin mümkün olduğunu buldu. Bir çizgenin bütün yönlendirmeleri üzerindeki en uzun yönlü yollar onun kromatik sayısını verir. Yönlü çizgeler için Euler teoremi de Bruijn dizilerini kurar ve bir tümevarım, her yönlü çizgede diğer bütün köşelere yakın bir köşe kümesi bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- yönlü döngüsü olmayan bir yönlü çizgenin topolojik sırasını ve herhangi bir yönlü çizgenin güçlü bileşenlerini Tarjan algoritmasıyla bulmak;
- güçlü yönlendirmeler üzerine Robbins teoremini ispatlamak;
- her turnuvanın bir Hamilton yolu olduğunu ve $n$ köşeli güçlü bir turnuvanın her köşesinden geçen, 3'ten $n$'ye kadar her uzunlukta bir döngüsü olduğunu ispatlamak;
- krallar ve puan dizileri üzerine Landau teoremlerini ispatlamak ve bir diziyi test etmek;
- Gallai-Roy teoremini ve döngüsüz yönlendirmelerin sayısı için Stanley sayımını ispatlamak;
- Euler devrelerinden de Bruijn dizileri kurmak;
- yönlü döngüsü olmayan bir yönlü çizgenin çekirdeğini ve herhangi bir yönlü çizgenin yarı çekirdeğini bulmak.

## Ön koşullar

D1'den [[walk|yürüyüşler]], [[graph-path|yollar]] ve [[graph-cycle|döngüler]], [[depth-first-search|derinlik öncelikli arama]] (@alg:dfs), [[bridge|köprüler]], Euler teoremiyle birlikte [[eulerian-circuit|Euler devreleri]] (@thm:euler-trail), Hall teoremi (@thm:hall), [[chromatic-number|kromatik sayı]] (@def:chromatic-number) ve bir alfabe üzerindeki [[word|kelimeler]] gerekir. Bölüm 1'den dereceleriyle birlikte [[directed-graph|yönlü çizgeler]] (@def:kcon-directed-graph, @eq:kcon-directed-handshake) ve kapalı kulak ayrışımları (@thm:kcon-closed-ears) gerekir. Bölüm 5'ten kromatik polinom ve Stanley teoremi (@thm:vcol-stanley) gerekir. Bölüm 7'den [[graph-orientation|yönlendirmeler]] (@def:lcol-orientation) ve [[digraph-kernel|çekirdekler]] (@def:lcol-kernel) gerekir.
