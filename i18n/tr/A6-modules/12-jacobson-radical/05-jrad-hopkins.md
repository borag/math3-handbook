---
title: Hopkins-Levitzki teoremi
source: content/A6-modules/12-jacobson-radical/05-jrad-hopkins.md
source_hash: "d261f58b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Yarı basit katmanlar

Bölüm 9, sol Artin halkasının sol Noether halkası olduğunu vaat etmişti. İspat, halkayı $J$'nin kuvvetleriyle katmanlara ayırır. Her katman yarı basittir ve yarı basit modüllerde iki zincir koşulu birbiriyle uyuşur.

::: lemma lem:jrad-semisimple-chains (Yarı basit bir modülde zincirler)
$M = \bigoplus_{a \in A} S_a$, basit modüllerin bir direkt toplamı olsun. O zaman $M$ ancak ve ancak $A$ sonlu ise Artin'dir ve yine ancak ve ancak $A$ sonlu ise Noether'dir. $A$ sonlu ise $M$'nin uzunluğu $|A|$'dır.
:::

::: proof
$A$ sonluysa $S_{a_1} \oplus \dots \oplus S_{a_i}$ toplamları $|A|$ uzunluğunda bir bileşim serisi oluşturur. Bu yüzden $M$ sonlu uzunluklu olur ve iki zincir koşulu da sağlanır (@thm:flen-finite-length). $A$ sonsuzsa $A$'nın birbirinden farklı $a_1, a_2, \ldots$ elemanlarını seçin. $\bigoplus_{i \leq n} S_{a_i}$ toplamları sonsuza kadar artar, $\bigoplus_{a \neq a_1, \dots, a_n} S_a$ toplamları ise sonsuza kadar azalır.
:::

::: lean lem:jrad-semisimple-chains
:::

## Teorem

::: theorem thm:jrad-hopkins-levitzki (Hopkins-Levitzki teoremi)
$R$ bir sol Artin halkası ve $M$ bir sol $R$-modül olsun. O zaman $M$ ancak ve ancak Noether ise Artin'dir ve bu durumda $M$ sonlu uzunluklu olur. Özel olarak $R$ sol Noether halkasıdır.
:::

::: proof
$J = J(R)$ ve $J^k = 0$ olsun (@thm:jrad-artinian-nilpotent). Şu zinciri ele alın:
$$ M \supseteq JM \supseteq J^2 M \supseteq \dots \supseteq J^k M = 0 . $$
Her $V_i = J^i M / J^{i+1} M$ katmanı $J$ tarafından sıfırlanır, bu yüzden $R/J$ üzerinde bir modüldür ve $R$-alt modülleri onun $R/J$-alt modülleridir. $R/J$ yarı basit olduğundan (@thm:jrad-semisimple-quotient), $V_i$ yarı basit bir modüldür (@thm:ssm-ring-modules).

$M$ Artin olsun. O zaman her $V_i$, bir alt modülün bölüm modülü olarak Artin'dir (@prop:flen-extension). @lem:jrad-semisimple-chains gereğince her $V_i$ sonlu uzunluklu olur. $J^kM = 0$ başlangıcından aşağı doğru $i$ üzerinde tümevarımla ve @thm:flen-length-additive ile her $J^iM$ sonlu uzunluklu olur, $M$ de öyledir. Böylece $M$ Noether'dir. $M$ Noether ise aynı argüman, Artin yerine Noether alınarak, sonlu uzunluğu verir. Bu yüzden $M$ Artin'dir. $M = R$ için bu, son cümleyi verir.
:::

::: lean thm:jrad-hopkins-levitzki
:::

İspat uzunluğu da verir: $\ell(M) = \sum_i \ell(J^i M / J^{i+1} M)$. $R = T_3(k)$ için $R$ sol modülüne bakın. $E_{jj}$ ile soldan çarpmak $j$. satırdaki elemanları korur, diğerlerini siler. Böylece $R/J \cong S_1 \oplus S_2 \oplus S_3$ olur. $E_{12}$ ile $E_{23}$'ün görüntülerinin gerdiği $J/J^2$ modülü $S_1 \oplus S_2$'dir ve $J^2 = kE_{13}$ modülü $S_1$'dir (@fig:jrad-filtration). Dolayısıyla $\ell(R) = 3 + 2 + 1 = 6 = \dim_k R$. $S_1$ çarpanı üç kez, $S_2$ iki kez ve $S_3$ bir kez görünür.

::: figure fig:jrad-filtration {fig=a6-jrad-filtration width=0.9}
$R = T_3(k)$ halkasının sol modül olarak $R \supset J \supset J^2 \supset 0$ filtrasyonu. Her katman yarı basittir: $R/J \cong S_1 \oplus S_2 \oplus S_3$, $J/J^2 \cong S_1 \oplus S_2$ ve $J^2 \cong S_1$. $E_{jl}$ elemanı $S_j$'nin bir kopyasını gerer, çünkü onu sabit tutan köşegen matris birimi $E_{jj}$'dir.
:::

$u = g - 1$ olmak üzere $R = \mathbb{F}_2[C_4] \cong \mathbb{F}_2[u]/(u^4)$ için dört katman $\mathbb{F}_2$'nin kopyalarıdır, dolayısıyla $\ell(R) = 4$ (@fig:jrad-loewy). $R$'de sıfırdan farklı her $f$, $i < 4$ ve $v$ bir tersinir eleman olmak üzere $u^i v$ biçimindedir. Bu yüzden idealler $0$, $(u^3)$, $(u^2)$, $(u)$ ve $R$'dir ve tek bir zincir oluştururlar.

::: figure fig:jrad-loewy {fig=a6-jrad-loewy width=0.6}
$u = g - 1$ olmak üzere $R = \mathbb{F}_2[C_4]$ halkasının katmanları. Her kutu, $J^i/J^{i+1}$ içindeki $u^i$ görüntüsünün gerdiği, aşikâr $\mathbb{F}_2$ modülünün bir kopyasıdır. $u$ ile çarpmak her kutuyu altındakine taşır ve en alttaki kutu $J^3 = \mathbb{F}_2 u^3$'tür.
:::

## Modül sürümü geçersizdir

Artin olmayan bir halka üzerinde, bir Artin modülün Noether olması zorunlu değildir. Prüfer grubu $\mathbb{Z}(p^\infty)$, Noether olmayan bir Artin $\mathbb{Z}$-modüldür (@prop:flen-prufer). Bu teoremle çelişmez, çünkü $\mathbb{Z}$ Artin değildir. $\mathbb{Z}$ halkası Noether'dir, bu yüzden karşıt yön de geçersizdir: bir Noether halkasının, $\mathbb{Z}$'nin kendisi gibi, Artin olmayan Noether modülleri vardır.

::: check chk:jrad-hopkins
1. $\mathbb{Z}/72$'nin uzunluğunu $R/J$, $J/J^2$ ve $J^2$ katmanlarından bulun.
2. $\mathbb{F}_3[C_6]$'nın kendi üzerinde bir modül olarak uzunluğunu bulun.
3. $\mathbb{Z}(p^\infty)$, $\mathbb{Z}$ üzerinde sonlu uzunluklu bir modül müdür?
:::
