---
title: Tam olarak k
source: content/D14-computational-complexity/04-polynomial-hierarchy/01-phie-opening.md
source_hash: "b611436a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $G$ çizgesi ve bir $k$ sayısı üç soru verir ve her biri farklı bir ispat ister. $G$'nin bir *bağımsız kümesi*, herhangi iki köşesi arasında ayrıt bulunmayan bir köşe kümesidir; *bağımsızlık sayısı* $\alpha(G)$ ise bir bağımsız kümenin en büyük büyüklüğüdür.

1. *$\alpha(G) \geq k$ midir?* Bir ispat, herhangi ikisi arasında ayrıt bulunmayan $k$ köşeden oluşan bir kümedir. Bu, D12'deki INDEPENDENT-SET problemidir ve NP-tamdır (@prop:ckl-independent-set).
2. *$\alpha(G) \leq k$ midir?* Şimdi önerme, $k + 1$ köşeli bütün kümeler hakkındadır: bunların hiçbiri bağımsız değildir. Bu, $\mathrm{NP}$ içindeki bir problemin tümleyenidir, dolayısıyla $\mathrm{coNP}$ içindedir (@def:npc-class-conp).
3. *$\alpha(G) = k$ midir?* Bu, ilk iki önermenin tümel evetlemesidir.

::: example ex:phie-five-cycle (5-döngü)
$C_5$'in köşeleri $0, 1, 2, 3, 4$ ve ayrıtları $\{i, i + 1\}$ olsun; burada $i + 1$, $5$ modülüne göre alınır. $\{1, 3\}$ kümesi bağımsızdır, dolayısıyla $\alpha(C_5) \geq 2$ olur. Her köşe, $5$ ayrıtın $2$'si üzerindedir. Bu yüzden $3$ köşede $6$ ayrıt ucu vardır ve en az bir ayrıtın her iki ucu da bu köşeler arasındadır. Böylece $\alpha(C_5) = 2$ olur (@fig:phie-exact).
:::

Her soru, polinom uzunluktaki kelimeler üzerinde niceleyiciler ve ardından polinom zamanda bir kontrol kullanır. Üçüncüsü “vardır” ile “her ... için” niceleyicilerini yan yana kullanır.

Niceleyiciler art arda da gelebilir. Bir *devre*, girdilerinin bir Boole fonksiyonunu $\wedge$, $\vee$ ve $\neg$ kapılarıyla hesaplar (Bölüm 6). Bir makine, bir devrenin değerini polinom zamanda hesaplar. Şu soruyu ele alalım:

4. *$C$ devresi, kendi fonksiyonu için en küçük devre midir?* Bu soru şunu söyler: daha az kapısı olan her $D$ devresi için $D(a) \neq C(a)$ olan bir $a$ girdisi vardır.

Burada “her $D$ için” önce gelir ve “bir $a$ vardır” ifadesindeki $a$, $D$'ye bağlıdır. 25 Aralık 2026 itibarıyla bu sorunun tek bir niceleyiciyle ya da yan yana iki niceleyiciyle nasıl yazılacağını kimse bilmiyor. Sıra önemlidir (@sec:spcx-tqbf).

F5, sayı kümelerini karar verilebilir bir bağıntının önündeki almaşık niceleyicilerin sayısına göre sınıflandırır (@def:ahier-sigma-n) ve düzeylerin farklı olduğunu ispatlar (@thm:ahier-proper). Bu bölümde nicelenen kelimeler polinom uzunluktadır ve bağıntıya polinom zamanda karar verilir. 25 Aralık 2026 itibarıyla bu düzeylerin herhangi ikisinin farklı olup olmadığını kimse bilmiyor.

::: check chk:phie-opening
1. Bağımsızlık sayısı hakkındaki üç sorudan hangileri $\mathrm{NP}$ içindedir, hangileri $\mathrm{coNP}$ içindedir? Her birinin niceleyicilerini belirtin.
2. Bir $G$ çizgesinin $6$ köşesi vardır ve $\{0, 2, 4\}$ ile $\{1, 3, 5\}$ kümeleri bağımsızdır. $\alpha(G) = 3$ olduğunun bir ispatı, bu kümelerden birinin yanında ne içermelidir?
3. Soru 4'ü niceleyiciler “vardır, her ... için” sırasında olacak şekilde yazın. O zaman ne söyler?
:::
