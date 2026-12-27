---
title: Projektif modüller
source: content/A6-modules/03-projective-modules/02-proj-lifting.md
source_hash: "c3cdea63"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kaldırma özelliği

::: definition def:proj-projective (Projektif modül)
Bir $P$ sol $R$-modülü için, sol $R$-modüllerinin her örten $p: M \to N$ homomorfizması ve her $f: P \to N$ homomorfizması için $pg = f$ olacak biçimde bir $g: P \to M$ homomorfizması varsa $P$'ye **projektif modül** (projective module) denir.
:::

::: lean def:proj-projective
:::

@lem:proj-free-lift gereğince her serbest modül projektiftir. Kaldırma genel olarak tek değildir ve tanım yalnızca bir tanesini ister. Projektif olmayan bir modül için bir örten dönüşüm ve kaldırması olmayan bir dönüşüm gerekir. $\mathbb{Z}$ üzerinde $\mathbb{Z}/2$ modülü böyle bir modüldür (@fig:proj-opening içindeki resim): $\mathbb{Z}/2$ modülünün birim dönüşümünün $\mathbb{Z} \to \mathbb{Z}/2$ üzerinden bir kaldırması, $g(1) \neq 0$ olan bir $g: \mathbb{Z}/2 \to \mathbb{Z}$ homomorfizması olurdu, ama $2g(1) = g(0) = 0$ eşitliği $g(1) = 0$ olmasını zorunlu kılar.

## Tek bir tanımın dört biçimi

::: theorem thm:proj-equivalent (Projektifliğin dört biçimi)
Bir $P$ sol $R$-modülü için aşağıdakiler denktir.

1. $P$ projektiftir.
2. Her $0 \to K \to M \xrightarrow{p} P \to 0$ kısa tam dizisi parçalanır.
3. $P$, serbest bir modülün direkt toplam terimidir: $F \cong P \oplus Q$ olacak biçimde bir $F$ serbest modülü ve bir $Q$ modülü vardır.
4. $P \cong eF$ olacak biçimde bir $F$ serbest modülü ve bir $e \in \operatorname{End}_R(F)$ idempotent elemanı vardır.

$P$, $n$ elemanla üretiliyorsa madde 3 ve madde 4 içindeki $F$ için $R^n$ alınabilir.
:::

::: proof
Madde 1'den madde 2 çıkar. $P$ modülünün birim dönüşümünü $p$ üzerinden kaldırın. Bu, $ps = \mathrm{id}_P$ olan bir $s: P \to M$ verir, dolayısıyla dizi parçalanır (@thm:modh-split, Bölüm 2 gereğince herhangi bir halka üzerinde geçerlidir).

Madde 2'den madde 3 çıkar. Serbest bir modülden $P$ üzerine örten bir $p: F \to P$ dönüşümü seçin; $P$, $n$ elemanla üretiliyorsa $F = R^n$ alın. $0 \to \ker p \to F \to P \to 0$ dizisi madde 2 gereğince parçalanır, dolayısıyla $F \cong P \oplus \ker p$ olur.

Madde 3'ten madde 1 çıkar. $i: P \to F$ ve $\pi: F \to P$, toplamın içine gömme ve izdüşüm olsun; yani $\pi i = \mathrm{id}_P$. $p: M \to N$ örten ve $f: P \to N$ olsun. $f\pi: F \to N$ dönüşümü, @lem:proj-free-lift gereğince $ph = f\pi$ olan bir $h: F \to M$ dönüşümüne kaldırılır. O zaman $g = hi$ için $pg = phi = f\pi i = f$ olur.

Madde 3 ve madde 4, @thm:lmod-summands-idempotents gereğince denktir. $F = P \oplus Q$ ayrışımı, $Q$ boyunca $P$ üzerine izdüşüm olan ve $eF = P$ sağlayan bir idempotent $e$ verir. Bir $e$ idempotenti ise $F = eF \oplus (1 - e)F$ verir.
:::

::: lean thm:proj-equivalent
:::

Her biçimin bir kullanımı vardır. Birincisi tanımdır ve bir dönüşüm verildiğinde kontrol edilecek olan odur. İkincisi, bir projektif modül üzerine örten dönüşümün her zaman bir kesiti olduğunu söyler. Üçüncüsü örnekler verir. Dördüncüsü, sonlu üreteçli bir projektif modülü $e^2 = e$ olan bir $e$ kare matrisine dönüştürür ve @sec:proj-idempotents bununla hesap yapar.

İkinci biçim, @sec:proj-free kısmının sonunu da açıklar. $0 \to 2\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$ dizisi parçalanmaz, dolayısıyla $\mathbb{Z}/2$, $\mathbb{Z}$ üzerinde projektif değildir. $S = M_2(k)$ üzerinde $0 \to Se_{22} \to S \to k^2 \to 0$ dizisi parçalanır ve @sec:proj-examples içinde $k^2$ sütun modülünün projektif olduğu görülür.

::: pitfall pit:proj-sub-quotient (Alt modüller ve bölüm modülleri)
Projektif bir modülün bir alt modülü ya da bir bölüm modülü projektif olmak zorunda değildir. $\mathbb{Z}/4$ halkası kendi üzerinde serbesttir ve alt modülü $2\mathbb{Z}/4\mathbb{Z} \cong \mathbb{Z}/2$, $\mathbb{Z}/4$ üzerinde projektif değildir (@exr:proj-z2-z4). Her modül bir serbest modülün bölüm modülüdür, dolayısıyla bölüm modülleri her şey olabilir. Biçim 3 gereğince yalnızca direkt toplam terimleri güvenlidir.
:::

## Projektif modüllerin toplamları

::: proposition prop:proj-direct-sum (Direkt toplamlar)
Sol $R$-modüllerinin $P = \bigoplus_{i \in I} P_i$ direkt toplamı, ancak ve ancak her $P_i$ projektifse projektiftir.
:::

::: proof
Her $P_i$ projektif olsun. $p: M \to N$ örten ve $f: P \to N$ olsun. Her $i$ için $f$ dönüşümünün $P_i$ üzerindeki kısıtlaması $f_i$, $pg_i = f_i$ olan bir $g_i: P_i \to M$ dönüşümüne kaldırılır. Bir direkt toplamdan çıkan homomorfizma, toplam terimlerinden çıkan herhangi bir homomorfizma ailesiyle verilir, dolayısıyla her $P_i$ üzerinde $g_i$ ile örtüşen bir $g: P \to M$ vardır. O zaman $pg$ ve $f$ her $P_i$ üzerinde aynıdır, yani $pg = f$ olur.

Tersine, $P$ projektif olsun ve $j$ sabit olsun. Biçim 3 gereğince $F$ serbest olmak üzere $P \oplus Q = F$ yazılır. O zaman $P_j \oplus \bigl(\bigoplus_{i \neq j} P_i \oplus Q\bigr) = F$ olur, dolayısıyla $P_j$, $F$ modülünün bir direkt toplam terimidir ve biçim 3 gereğince projektiftir.
:::

::: lean prop:proj-direct-sum
:::

Özel olarak, projektif bir modülün direkt toplam terimi projektiftir ve $P$ ile $Q$ projektifse $P \oplus Q$ projektiftir. $I$ indis kümesi sonsuz olabilir. Sonlu üreteçli olmayan bir projektif modül, sonsuz rankı olan bir serbest modülün toplam terimidir.

::: check chk:proj-lifting
1. @thm:proj-equivalent içindeki biçim 2'yi kullanarak $\mathbb{Z}/3$ modülünün $\mathbb{Z}$ üzerinde projektif olmadığını gösterin.
2. $P \oplus Q$ serbest olacak biçimde $P$ ve $Q$ modülleri verilsin. $Q$ modülünün projektif olduğunu gösterin.
3. Bir $k$ cismi üzerinde her $k$-modülü neden projektiftir?
:::
