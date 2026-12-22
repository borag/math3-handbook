---
title: Alıştırmalar
source: content/D12-algorithms/11-np-reductions/exercises.md
source_hash: "d4aa44f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:npc-encode-graph {level=1}
Köşeleri 0, 1, 2, 3 olan 4-döngüyü bir komşuluk matrisi kodu olarak ve ikili düzende bir ayrıt listesi olarak yazın. Köşe sayısını başa koyun. Her kodun kaç biti var? Her kodlama için hiçbir çizgenin kodu olmayan bir dizgi verin.
:::

::: exercise exr:npc-certificates-hand {level=1}
Bu evet örnekleri için sertifikalar verin ve doğrulayıcının her biri için neyi test ettiğini söyleyin. Örnekler şunlardır: @fig:npc-complement içindeki çizge ve $k = 2$ için CLIQUE; o resimdeki $\overline G$ tümleyeni için HAM-CYCLE; $(7, 11, 13, 17, 19;\ 50)$ için SUBSET-SUM; 221 için COMPOSITE.
:::

::: exercise exr:npc-reduce-hand {level=1}
@prop:npc-independent-clique indirgemesini köşeleri 1, 2, 3, 4, 5 olan yola ve $k = 3$ değerine uygulayın. $\overline G$ çizgesini çizin, içinde 3 köşeli bir klik bulun ve bunun yolun bir bağımsız kümesi olduğunu kontrol edin.
:::

::: exercise exr:npc-unary-subset-sum {level=2}
UNARY-SUBSET-SUM, bütün sayıları birli düzende, $1^{a_1} 0 1^{a_2} 0 \cdots 0 1^t$ biçiminde yazılan SUBSET-SUM olsun. Bunun P içinde olduğunu gösterin. Bu neden SUBSET-SUM'ın P içinde olduğunu göstermez?
:::

::: exercise exr:npc-divisor-search {level=2}
DIVISOR, ikili düzende yazılmış $(x, y)$ sayı ikililerinden, $x$'in $2 \le d \le y$ koşulunu sağlayan bir $d$ böleni olanların kümesi olsun. DIVISOR'un NP içinde olduğunu gösterin. DIVISOR'a karar veren bir yöntemin $x$'in asal çarpanlara ayrılışını $O((\log x)^2)$ çağrıyla bulduğunu gösterin.
:::

::: exercise exr:npc-preorder {level=2}
Her $A$ için $A \le_p A$ olduğunu gösterin. $A \in \mathrm{P}$ ise ve $B$ ne $\emptyset$ ne de $\{0, 1\}^*$ ise $A \le_p B$ olduğunu gösterin. $B$ neden bu iki kümeden biri olmamalıdır?
:::

::: exercise exr:npc-union-intersection {level=2}
NP'nin birleşim ve kesişim altında kapalı olduğunu gösterin: $A, B \in \mathrm{NP}$ ise $A \cup B$ ve $A \cap B$ NP içindedir. Aynısını P için gösterin.
:::

::: exercise exr:npc-search-ham {level=2}
$D$, HAM-CYCLE'a karar versin. $m$ ayrıtlı bir çizge için, varsa $G$'nin bir Hamilton döngüsünü $D$'yi en çok $m + 1$ kez çağırarak bulan bir algoritma verin. Sonunda kalan ayrıtların bir Hamilton döngüsü oluşturduğunu ispatlayın.
:::

::: exercise exr:npc-one-tape {level=3}
$t(n) \ge n$ süresinde çalışan $k$ şeritli bir Turing makinesinin, $O(t(n)^2)$ sürede tek şeritli bir makineyle benzetilebileceğini gösterin. İpucu: $k$ şeridi $k$ izde tek bir şeritte tutun ve her kafanın bulunduğu yere bir işaret koyun. Benzetimin bir adımı şeridin kullanılan kısmını iki kez taramalı.
:::

::: exercise exr:npc-space {level=3}
Bir makine, uzunluğu $n$ olan girdilerde en çok $p(n)$ hücreye uğruyorsa polinom bellek alanında çalışır. @thm:npc-np-in-exp içindeki aramanın polinom bellek alanında çalıştığını, böylece NP içindeki her probleme polinom bellek alanında karar verildiğini gösterin. Süre neden aynısını göstermez?
:::

::: exercise exr:npc-p-np-conp {level=3}
$\mathrm{P} = \mathrm{NP}$ ise $\mathrm{NP} = \mathrm{coNP}$ olduğunu gösterin. Ayrıca en az bir NP-tam problem coNP içindeyse $\mathrm{NP} = \mathrm{coNP}$ olduğunu gösterin.
:::

::: exercise exr:npc-halting {level=3}
HALT, $M$ Turing makinesinin $x$ girdisinde durduğu $(M, x)$ ikililerinin kümesi olsun. HALT'ın NP-zor olduğunu gösterin. İpucu: $V$ doğrulayıcılı bir $A \in \mathrm{NP}$ için $x$'i, $x$'in bütün sertifikalarını deneyen ve biri işe yarayınca duran bir makineye eşleyin.
:::

::: exercise exr:npc-edmonds-paper {level=4 source=edmonds1965}
Edmonds [@edmonds1965], bir konu dışı bölümünde verimli ya da iyi bir algoritmayla neyi kastettiğini açıklar. Bu bölümü okuyun. Onun kavramını ve gerekçelerini belirtin ve bunu P sınıfıyla karşılaştırın. Sonra en büyük eşlemenin büyüklüğü için Tutte-Berge formülünün, “$G$'nin $k$ ayrıtlı bir eşlemesi var mı?” sorusunun iki cevabı için de kısa sertifikalar verdiğini açıklayın. Böylece bu problem, onun algoritması olmadan bile $\mathrm{NP} \cap \mathrm{coNP}$ içindedir.
:::

::: exercise exr:npc-hartmanis-paper {level=4 source=hartmanis1965}
Hartmanis ve Stearns [@hartmanis1965], problem sınıflarını çok şeritli Turing makinelerinin süresiyle tanımlar. Zaman karmaşıklığı sınıfı tanımlarını ve hiyerarşi teoremlerini okuyun. Teoremi belirtin ve onun P'nin EXP'nin öz alt kümesi olduğunu neden gösterdiğini açıklayın.
:::

::: exercise exr:npc-ladner-paper {level=4 source=ladner1975}
Ladner [@ladner1975], $\mathrm{P} \ne \mathrm{NP}$ olduğunda NP içinde olup ne P içinde ne de NP-tam olan bir problem kurar. Yapıyı okuyun. Bu küme, girdi uzunluklarının bazı aralıklarında bir NP-tam problemle uyuşur, bazılarında boştur ve aralıkları yavaş bir hesaplama seçer. Polinom zamanlı her makinenin neden bir aralıkta başarısız olduğunu, NP-tam problemden yapılan her indirgemenin neden bir aralıkta başarısız olduğunu ve kümenin neden NP içinde kaldığını açıklayın.
:::

::: exercise exr:npc-fortnow-paper {level=4 source=fortnow2009}
Fortnow [@fortnow2009], $\mathrm{P} = \mathrm{NP}$ olan bir dünyayı ve $\mathrm{P} \ne \mathrm{NP}$ olduğunu ispatlamaya yönelik birkaç yaklaşımı, karşılaştıkları engellerle birlikte anlatır. O dünyaya ilişkin anlatımını özetleyin, yaklaşımları ve her birinin neden başarılı olamadığını sıralayın. Bunlardan hangileri @sec:npc-conp içindeki Baker, Gill ve Solovay engeliyle karşılaşır?
:::

::: exercise exr:npc-adder-compute {level=2 compute=true}
İkili düzende yazılmış iki sayıyı toplayan bir Turing makinesi yazın ve `examples/D12/np` içindeki `Run` ile çalıştırın. Girdiyi sütunlar hâlinde verin: her basamak için, o basamağın iki bitini taşıyan bir simge, en düşük basamak önce olacak şekilde. $n \le 7$ için $n$ bitlik bütün sayı çiftlerinde adımları sayın. Sonra girdiyi $x + y$ biçiminde, iki sayı arka arkaya olacak şekilde alan tek şeritli bir makineyle karşılaştırın: adım sayısı nasıl büyür?
:::
