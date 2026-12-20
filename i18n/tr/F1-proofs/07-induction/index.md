---
title: Tümevarım ve özyineleme
source: content/F1-proofs/07-induction/index.md
source_hash: "5b5d2598"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dokuz dominoyu, her biri devrilirken bir sonrakini devirecek kadar yakın olacak biçimde bir sıraya dizin. İlkini itin. Ne olacağını bilmek için bütün sırayı izlemeniz gerekmez: ilk domino siz ittiğiniz için devrilir ve devrilen her domino kendinden sonrakini de devirir. Demek ki her domino devrilir. @fig:dominoes içindeki resim, sırayı üçüncü dominonun devrilmeye başladığı anda gösteriyor.

::: figure fig:dominoes {fig=f1-dominoes width=0.8}
Bir domino sırası. İtme 0 numaralı dominoyu devirir ve devrilen her domino bir sonrakini devirir. $n$ numaralı domino bir $P(n)$ önermesini temsil eder: itme $P(0)$'ın ispatıdır, “$k$ numaralı domino devrilirse $k + 1$ numaralı domino devrilir” kuralı ise $P(k)$'nin $P(k + 1)$'i gerektirdiğinin ispatıdır.
:::

Bu bölüm dominoları bir ispat yöntemine dönüştürür. Her $n$ doğal sayısı hakkında bir önerme, örneğin “$1 + 2 + \dots + n = n(n + 1)/2$”, her $n$ için bir tane olmak üzere sonsuz bir önerme listesidir. Bunları tek tek kontrol edemezsiniz. Tümevarım hepsini iki sonlu işle ispatlar: ilk önermenin bir ispatı ve her önermenin bir sonrakini verdiğinin bir ispatı. Aynı fikirle bir şeyler tanımlanabilir de. Özyinelemeli bir tanım bir ilk değer ve her değeri kendinden öncekilerden hesaplayan bir kural verir; $0! = 1$ ve $(n + 1)! = (n + 1) \cdot n!$ gibi. Tümevarım ile özyineleme birlikte yürür: özyinelemeyle tanımlarız, tanımladığımız şeyler hakkındaki olguları tümevarımla ispatlarız. Son kısım Lean'in ikisini nasıl yaptığını ve Lean'deki tümevarımla ispatların neden tam iki hedefi olduğunu gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- başlangıç adımı, tümevarım hipotezi ve tümevarım adımı açıkça belli olan bir tümevarımla ispat yazmak ve yanlış bir ispattaki hatayı bulmak;
- toplam formüllerini, eşitsizlikleri ve bölünebilme olgularını tümevarımla ispatlamak;
- bir ispatın ne zaman güçlü tümevarım ya da bir kümenin en küçük elemanını gerektirdiğine karar vermek ve böyle ispatlar yazmak;
- dizileri özyinelemeyle tanımlamak, toplam ve çarpım gösterimi, faktöriyeller ve Fibonacci sayılarıyla hesap yapmak;
- binom katsayılarını Pascal kuralıyla hesaplamak ve $(a + b)^n$ ifadesini binom teoremiyle açmak;
- Lean'de tümevarımla yazılmış kısa bir ispatı okumak ve iki hedefini adlandırmak.

## Ön koşullar

Bölüm 1 ile 3 arasındaki mantık gerekir: koşullu önermeler (@def:implication), “her $x$ için” ve “vardır”, doğrudan ispatlar ve çelişkiyle ispatlar. Bölüm 4'ten kümeler ve alt kümeler (@def:subset), Bölüm 5'ten fonksiyonlar (@def:function) ve diziler (@def:sequence) gerekir. Okuldan kuvvetlerin ve kesirlerin cebiri ile “$a$, $b$'yi böler” ifadesinin anlamı gerekir: bir $k$ tam sayısı için $b = ak$. Bölüm 8 bölünebilmeyi kesin olarak tanımlar.
