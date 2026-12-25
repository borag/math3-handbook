---
title: Yanlış bir inanç
source: content/P5-information-theory/02-divergence-information/01-mutu-opening.md
source_hash: "0015afa2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir madenî paranın tura gelme olasılığı $0.5$'tir. Bir oyuncu bu olasılığın $0.9$ olduğuna inanıyor. Her atıştan önce bütün parasını böler: bir parçasını turaya, geri kalanını yazıya koyar. Banka, gelen yüze konan paranın iki katını geri öder. Yanlış inanç ona neye mal olur?

Turaya $b$ parçasını koyan bir oyuncunun parası turadan sonra $2b$ ile, yazıdan sonra $2(1 - b)$ ile çarpılır. Demek ki $50$ turanın geldiği $100$ atış, parayı $(4b(1 - b))^{50}$ ile çarpar. $b = 0.5$ için bu $1$'dir. $b = 0.9$ için $0.36^{50}$'dir ve bu, $10^{-22}$'den küçüktür.

Logaritma çarpımı bir toplama dönüştürür. Bir atışta $\log(\text{para})$ değerinin ortalama değişimi şudur:
$$ 0.5 \log(2 \cdot 0.9) + 0.5 \log(2 \cdot 0.1) = 0.5 \cdot 0.848 - 0.5 \cdot 2.322 = -0.737 . $$ {#eq:mutu-bet}
Demek ki inancına güvenen bir oyuncu, her atışta ortalama olarak parasının $0.737$ ikiye katlanmasını kaybeder. $50$ turanın geldiği $100$ atıştan sonra parası $2^{-73.7}$ çarpanını almıştır.

## Öteki hata

Şimdi madenî paranın tura gelme olasılığı $0.9$ olsun ve oyuncu paranın hilesiz olduğuna inansın. Her yüze parasının yarısını koyar ve parası hiç değişmez. Hiçbir şey kaybetmez ama bir kazancı kaçırır. Gerçek olasılığı bilen bir oyuncu turaya $0.9$ koyar. Onun ortalama değişimi her atış için şudur:
$$ 0.9 \log(2 \cdot 0.9) + 0.1 \log(2 \cdot 0.1) = 0.763 - 0.232 = 0.531 $$ {#eq:mutu-bet-two}
Yanlış inancın bedeli $0.531$ ikiye katlanmadır, $0.737$ değil. Demek ki iki hatanın bedelleri farklıdır. Yanlış bir şeyden neredeyse emin olmak, fazla temkinli olmaktan daha kötüdür.

Olasılık $0.9$ olduğunda $b = 0.9$ en iyi seçim midir? İkisi de $0$ ile $1$ arasında olan ve uçlarda olmayan $a$ olasılığı ve $b$ bahsi için ortalama değişim $1 + a \log b + (1 - a) \log(1 - b)$ olur. Bunun $b$'ye göre türevi $\frac ab - \frac{1 - a}{1 - b}$ ile aynı işaretlidir, bu yüzden $b < a$ için pozitif, $b > a$ için negatiftir. En iyi bahis $b = a$'dır. Bu nedenle yukarıdaki her iki oyunda da bedel, en iyi ortalama değişimden oyuncunun ortalama değişiminin çıkarılmasıyla bulunur:
$$ a \log \frac ab + (1 - a) \log \frac{1 - a}{1 - b} . $$ {#eq:mutu-cost}

## Aynı bedel, soru sayısıyla

Aynı sayı Bölüm 1'deki soru oyununda da ortaya çıkar. Orada olasılığı $2^{-k}$ olan bir $x$ harfi, cevabı evet ya da hayır olan $k$ soruyla bulunur. Birinin sekiz harf üzerinde $q = (\frac12, \frac14, \frac18, \frac1{16}, \frac1{64}, \frac1{64}, \frac1{64}, \frac1{64})$ dağılımına inandığını varsayalım. Bu harfler için $1, 2, 3, 4, 6, 6, 6, 6$ soru sorar. $q$ doğruysa ortalama $2$ soruya ihtiyacı vardır; bu, $q$'nun entropisidir.

Ama sekiz harfin hepsi aynı olasılığa sahip olsun. O zaman ortalama $\frac{34}8 = 4.25$ soruya ihtiyacı olur, oysa bunu bilen bir oyuncuya üç soru yeter. Yanlış inancın bedeli her harf için $1.25$ sorudur.

Bunun yerine $q$ doğruysa ve biri düzgün dağılıma inanıyorsa, ortalama $2$ sorunun yettiği yerde her zaman $3$ soru sorar. Bu hatanın bedeli $1$ sorudur. İki yön yine farklıdır.

Sonraki kısım bu bedele bir ad verir ve onun hiçbir zaman negatif olmadığını ispatlar. Bölümün geri kalanı onu üç çeşit soru için kullanır. Bir değişken bir başkası hakkında ne kadar şey söyler ve bunun ne kadarı gürültüden sonra kalır? Kaç örneklem iki dağılımı birbirinden ayırır? Bir dağılımın yalnızca bazı ortalamalarını bildiğimizde hangi dağılımı seçmeliyiz?

::: check chk:mutu-opening
1. Madenî paranın tura gelme olasılığı $0.5$'tir ve oyuncu bu olasılık $0.75$'miş gibi bahse girer. Her atış için $\log(\text{para})$ değerinin ortalama değişimi nedir?
2. İlk oyundaki oyuncu her seferinde bütün parasını turaya koyar. $\log(\text{para})$ değerine ne olur ve $a = 0.5$ ve $b = 1$ için @eq:mutu-cost ifadesinin değeri nedir?
:::
