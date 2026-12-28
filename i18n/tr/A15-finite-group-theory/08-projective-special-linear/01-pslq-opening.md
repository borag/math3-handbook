---
title: "Bir sayı, iki grup"
source: content/A15-finite-group-theory/08-projective-special-linear/01-pslq-opening.md
source_hash: "cd7fbad2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Elemanları $\mathbb{F}_2 = \{0, 1\}$ cisminde olan bir $3 \times 3$ matris alın ve determinantının 0'dan farklı olmasını isteyin. Birinci sütun, sıfırdan farklı 7 vektörden herhangi biri olabilir. İkincisi 0'dan ve birinciden farklı olmalıdır; bu, geriye 6 vektör bırakır. Üçüncüsü ilk ikisinin dört kombinasyonundan farklı olmalıdır; bu, geriye 4 vektör bırakır. Demek ki $\mathrm{GL}_3(2)$ grubunun $7 \cdot 6 \cdot 4 = 168$ elemanı vardır.

Şimdi $\mathbb{F}_7$ cismi üzerinde determinantı 1 olan $2 \times 2$ matrisleri alın. Bunlardan $(49 - 1)(49 - 7)/6 = 336$ tane vardır. Bir $M$ matrisi, $\{0, 1, \dots, 6, \infty\}$ projektif doğrusu üzerinde @eq:prim-fractional içindeki kesirli doğrusal dönüşümle etki eder ve $M$ ile $-M$ aynı dönüşümü verir. Demek ki bu dönüşümler, $336/2 = 168$ elemanlı bir grup oluşturur. Bu gruba $\mathrm{PSL}_2(7)$ diyoruz.

Birinci grup 7 noktayı, ikincisi 8 noktayı permüte eder, bkz. @fig:pslq-opening. Yedi nokta $\mathbb{F}_2^3$'ün sıfırdan farklı vektörleridir ve Fano düzleminin doğruları $\{u, v, u + v\}$ kümeleridir. Demek ki noktaların, doğruları doğrulara gönderen bir $g$ permütasyonu $g(u + v) = g(u) + g(v)$ eşitliğini sağlar. $g(0) = 0$ alınırsa $g$ doğrusaldır ve $\mathrm{GL}_3(2)$ grubundadır.

İki grubun matrislerinin boyutları farklıdır ve cisimlerinin karakteristikleri de farklıdır. Mertebelerin aynı olması bir rastlantı mıdır? İlk test olarak elemanların mertebelerini karşılaştırabiliriz.

::: example ex:pslq-gl3 (Birinci grubun elemanlarının mertebeleri)
$V = \mathbb{F}_2^3$ ve $1 \ne g \in \mathrm{GL}_3(2)$ olsun. Mertebesi 2, 4 ve 3 olan elemanları bu sırayla sayıyoruz.

*Mertebe 2.* O zaman $(g - 1)^2 = g^2 - 1 = 0$'dır, dolayısıyla $g - 1$'in görüntüsü çekirdeğinin içindedir. $\dim V = 3$ olduğundan görüntünün boyutu 1'dir. Demek ki bir $a \ne 0$ vektörü ve $f(a) = 0$ olan bir $f \ne 0$ doğrusal formu ile $g(v) = v + f(v)a$'dır. 7 tane $f$ formu vardır ve her çekirdekte sıfırdan farklı 3 tane $a$ vektörü vardır. Bu, 21 eleman verir.

*Mertebe 4.* $g$'nin mertebesi 2'nin bir kuvveti ise $N = g - 1$'in bir kuvveti 0'dır. $\dim V = 3$ olduğundan bu, $N^3 = 0$ demektir ve $g^4 = 1 + N^4 = 1$ olur. Mertebe ancak ve ancak $N^2 = g^2 - 1 \ne 0$ ise 4'tür. $N^2v \ne 0$ ise $v, Nv, N^2v$, $V$'nin bir tabanıdır ve bu taban $N$'yi belirler. Tersine, 168 tabanın her biri böyle bir $N$'den gelir. $N^2v \ne 0$ olan $v$ vektörleri bir düzlemin dışındaki dört vektördür, dolayısıyla her $N$'ye dört taban karşılık gelir. Bu, $168/4 = 42$ eleman verir.

*Mertebe 3.* $x^3 - 1 = (x - 1)(x^2 + x + 1)$ olduğundan $V$ uzayı, $L = \ker(g - 1)$ ile $E = \ker(g^2 + g + 1)$'in direkt toplamıdır. $\langle g \rangle$ grubu $E$'nin sıfırdan farklı vektörlerini üçer elemanlı yörüngelerde hareket ettirir, dolayısıyla $3$, $\lvert E \rvert - 1$'i böler. $g \ne 1$ olduğundan $E \ne 0$'dır ve böylece $\dim E = 2$'dir. $L \not\subset E$ olan bir $L$ doğrusu ile bir $E$ düzleminden oluşan $7 \cdot 4 = 28$ ikili vardır. $\mathrm{GL}_2(2) \cong S_3$ olduğundan $E$ üzerinde mertebesi 3 olan iki eleman vardır. Bu, 56 eleman verir. $g$ ile değişmeli olan bir eleman $L$'yi ve $E$'yi korur ve $E$ üzerinde $g$ ile değişmelidir. Demek ki $g$'nin bir kuvvetidir. Böylece hiçbir elemanın mertebesi 3'ün 3'ten büyük bir katı değildir.

*Geri kalanlar.* $168 - 1 - 21 - 42 - 56 = 48$'dir. $g$ bu 48 elemandan biri olsun. Mertebesi 2'nin bir kuvveti değildir ve 3'e bölünmez, dolayısıyla $g$'nin bir $h$ kuvvetinin mertebesi 7'dir. Bu eleman sıfırdan farklı 7 vektörü tek bir devirde permüte eder. Bir 7-devirle değişmeli olan permütasyonlar onun kuvvetleridir, dolayısıyla $g$'nin mertebesi 7'dir.

| mertebe | 1 | 2 | 3 | 4 | 7 |
| --- | --- | --- | --- | --- | --- |
| eleman sayısı | 1 | 21 | 56 | 42 | 48 |
:::

@ex:pslq-partition-seven örneğinde $\mathrm{PSL}_2(7)$ grubunun elemanlarını farklı bir yolla sayıyor ve aynı beş sayıyı buluyoruz. Gerçekten de iki grup izomorftur. Daha fazlasını ispatlıyoruz: mertebesi 168 olan her basit grup $\mathrm{PSL}_2(7)$'ye izomorftur ve $\mathrm{GL}_3(2)$ basittir (@thm:pslq-168). İspat bir izomorfizmadan başlamaz. Mertebesi 168 olan bilinmeyen bir basit grubu alır ve $\mathbb{F}_7$ üzerindeki projektif doğruyu onun içinde bulur.

İki grup da iki parametreli aynı ailedendir: $q$ elemanlı cisim üzerinde determinantı 1 olan $n \times n$ matrislerin, skaler çarpan farkıyla alınan $\mathrm{PSL}_n(q)$ grupları. Küçük iki istisna dışında bunların hepsi basittir. İspat, kendileriyle kolayca hesap yapılabilen yeterince çok eleman gerektirir. Bu elemanlar transveksiyonlardır. Onlarla daha önce karşılaştık: yukarıdaki, mertebesi 2 olan 21 tane $v \mapsto v + f(v)a$ elemanı.

::: check chk:pslq-opening
1. $\mathbb{F}_5$ üzerinde determinantı 1 olan $2 \times 2$ matrisleri sayın. Bunlar $\mathbb{F}_5$ üzerindeki projektif doğrunun kaç dönüşümünü verir?
2. $g \in \mathrm{GL}_3(2)$'nin mertebesi 7 olsun. Mertebesi 7 olan 48 elemanın kaçı $g$'nin kuvvetidir? Grubun kaç Sylow 7-alt grubu vardır?
3. Mertebesi 2 olan $v \mapsto v + f(v)a$ elemanı sıfırdan farklı hangi vektörleri sabit bırakır?
:::
