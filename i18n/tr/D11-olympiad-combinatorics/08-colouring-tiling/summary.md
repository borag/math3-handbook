---
title: Özet
source: content/D11-olympiad-combinatorics/08-colouring-tiling/summary.md
source_hash: "aa47c4a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Boyama argümanı hücreleri boyar, her karonun belirli bir biçimde eklediği bir nicelik bulur ve toplamı tahtadaki değerle karşılaştırır. Dominolar bir koyu ve bir açık hücre kaplar, bu yüzden kesilmiş satranç tahtası döşenemez (@ex:tile-mutilated).
- Bir boyama, hiçbir döşemenin var olmadığını ispatlar. Karşı yön için bir yapı gerekir. Bir koyu ve bir açık hücresi çıkarılmış satranç tahtası, bütün hücrelerden geçen kapalı bir yolu keserek her zaman döşenebilir (@thm:tile-gomory).
- $(x + y) \bmod k$ boyaması, $1 \times k$ çubukların $a \times b$ tahtasını ancak ve ancak $k$, $a$ ya da $b$'yi bölüyorsa döşediğini gösterir (@thm:tile-bars). Öbür köşegenler boyunca ikinci bir boyama, eksik bir hücrenin yerini bulur (@ex:tile-monomino).
- L-trominolar, dört çeyrek üzerinde bir tümevarımla, kenarı $2^n$ olan ve herhangi bir hücresi çıkarılmış tahtayı döşer (@thm:tile-tromino). T-tetrominoların her biri satranç tahtası dengesini 2 bozar, bu yüzden bir döşemede bunlardan çift sayıda vardır ve $8$, $mn$'yi böler (@prop:tile-t-tetromino).
- Her karoda 0 olan bir ağırlık, döşenmiş her tahtada 0'dır (@prop:tile-weights). $\omega^{x + y}$ karmaşık ağırlığı, renk sayımını iki geometrik toplama çevirir. Yarım birimlik bir dama tahtası, bir kenarı tam sayı olan dikdörtgenlere kesilmiş bir dikdörtgenin de bir kenarının tam sayı olduğunu ispatlar (@thm:tile-integer-side).
- Her hamlenin bilinen bir biçimde değiştirdiği bir boyama, hamlelerin bir değişmezidir. $(x + y) \bmod 3$ boyaması IMO 1993 solitaire oyununu çözer (@prop:tile-solitaire) ve iki boyama birlikte dört satırlı tahtada kapalı bir at turunu dışarıda bırakır (@prop:tile-knight).
- İki satırlı tahtanın domino döşemeleri Fibonacci sayılarıyla sayılır. Üç satırlı tahtanınkiler, bir köşesi çıkarılmış tahta için ikinci bir sayımla $T(3, n) = 4 T(3, n - 2) - T(3, n - 4)$ bağıntısını sağlar (@prop:tile-three-by-n). Her seferinde bir sütunu dolduran bir program, herhangi bir tahtanın döşemelerini sayar (@alg:tile-count). Kasteleyn, Temperley ve Fisher formülü ise bunları kosinüslerin çarpımı olarak verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $T(m, n)$ | $m$ satırlı ve $n$ sütunlu tahtanın domino döşemelerinin sayısı | @sec:tile-counting |
