---
title: "Bağlantı: sonlu otomatlar"
source: content/F5-computability/02-turing-machines/06-turm-link-d2.md
source_hash: "009213f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Turing makineleri olarak otomatlar {#sec:turm-automata-link link=D2}

Bu kısım, bölümü D2'deki [[finite-automaton|sonlu otomatlara]] (@def:tfm-automaton) bağlar ve cildin geri kalanı ona dayanmaz. Bir otomat bir kelimeyi soldan sağa, her seferinde bir harf okur ve durumundan başka hiçbir şey tutmaz. Bir Turing makinesi de aynısını yapabilir: kafanın altındaki harfi okur, sağa gider ve hiç geri bakmaz. Yani bir otomat, kafası yalnızca sağa giden bir Turing makinesidir. Makinenin eklediği şey, geri dönebilen kafadır.

::: proposition prop:turm-automaton (Otomatlar sağa giden Turing makineleridir) {lean="none: this library has no link yet between Mathlib's automata and the machines of this chapter"}
1. $A$, durumları $S$, başlangıç durumu $s_0$ ve geçişleri $\delta_A$ olan, $\Sigma$ üzerinde bir sonlu otomat olsun. Durumları $S$, başlangıç durumu $s_0$ ve satırları her $s \in S$ ile $a \in \Sigma$ için $s, a \mapsto a, \mathrm{R}, \delta_A(s, a)$ olan $M_A$ Turing makinesinin çalışması şöyledir. Her $w$ kelimesinde $|w|$ adım sonra, $A$'nın $w$ üzerinde bittiği durumda durur.
2. $M$, her adımda kafasını sağa götüren bir Turing makinesi ve $H$ de onun durumlarından oluşan bir küme olsun. $M$'nin bir $H$ durumunda durduğu $w \in \Sigma^*$ kelimeleri [[regular-language|düzenli bir dil]] oluşturur.
:::

::: proof
1. $w$'nin harflerini D2'deki gibi $a_1 \cdots a_n$ diye numaralayın; böylece $a_i$, $i - 1$ numaralı hücrededir. $i$ üzerinden tümevarımla, $i \le |w|$ adım sonra $M_A$'nın kafası $i$ numaralı hücrededir, şerit hâlâ $w$'yi tutar ve durum, $A$'nın $a_1 \cdots a_i$ okuduktan sonra bulunduğu $s_i$ durumudur. $|w|$ adım sonra kafa bir boşluğun üzerindedir ve $M_A$'nın boşluk için satırı yoktur, bu yüzden $s_{|w|}$ durumunda durur.
2. $Q$, $M$'nin durumları olsun. Kafa girdinin her hücresini, oraya ilk vardığında bir kez okur. Bu yüzden kafa girdiyi terk edene kadar olan çalışma, harflerle teker teker belirlenir. Durumları, $Q$ durumları ile her $q$ durumunun “$M$, $q$ durumunda durdu” anlamına gelen bir $[q]$ kopyası olan bir otomat kurun. $q$ durumundan $a$ harfi üzerinde, $\delta(q, a) = (b, \mathrm{R}, p)$ ise $p$'ye, $\delta(q, a)$ tanımsız ise $[q]$'ya gider; $[q]$'dan $[q]$'da kalır. Girdi $q$ durumunda bittiğinde kafa bir boşluğun üzerindedir ve sağında yalnızca boşluklar vardır, bu yüzden çalışmanın geri kalanı $w$'ye bağlı değildir. Ya $|Q|$ adım içinde bir $g(q)$ durumunda durur ya da bir durumu tekrarlar ve hiç durmaz. Kabul durumları, $q \in H$ olan $[q]$'lar ile $g(q)$ tanımlı ve $H$ içinde olan $q$'lardır.
:::

Demek ki durma durumu cevap sayılırsa, yalnızca sağa giden makineler tam olarak düzenli dilleri kabul eder. Cevabını şeride yazan bir makineyi kurmak da aynı ölçüde kolaydır. $M_A$'nın satırlarını, her harfi silecek biçimde değiştirin. Boşlukta, bir kabul durumunda $1$, diğerlerinde $0$ yazan bir satır ve kafayı onun üzerine geri götüren bir satır ekleyin. Yeni makine $A$'nın diline $|w| + 2$ adımda karar verir. Yani her düzenli dil karar verilebilirdir. @fig:turm-automaton içindeki resim, iki durumlu bir otomat için $M_A$'yı çalıştırır.

::: figure fig:turm-automaton {fig=f5-turm-automaton width=1.0}
Solda, $\{ 0, 1 \}$ üzerindeki çift sayıda $1$ içeren kelimeleri kabul eden, $e$ ve $o$ durumlu otomat. Sağda, ondan kurulan $M_A$ Turing makinesinin $1001$ üzerindeki çalışması. Şerit hiç değişmez ve kafa hiç dönmez; çalışma $4$ adım sonra $e$ durumunda durur, yani kelime kabul edilir.
:::

Karşıtı doğru değildir. @prop:turm-palindromes gereğince $\{ 0, 1 \}$ üzerindeki palindromlar karar verilebilirdir ve düzenli değildir. $m$ durumlu bir otomatın onları kabul ettiğini varsayın. $i = 0, \dots, m$ için $0^i$ biçimindeki $m + 1$ kelime arasında, güvercin yuvası ilkesine göre, $i < j$ olan iki kelime $0^i$ ve $0^j$ otomatı aynı duruma götürür. Otomat bu durumdan $1\,0^i$ okur, bu yüzden $0^i\,1\,0^i$ üzerinde ve $0^j\,1\,0^i$ üzerinde aynı durumda biter. İkisini de kabul eder ya da ikisini de etmez. Oysa birinci kelime bir palindromdur, ikincisi değildir.

İspat, bir otomatta neyin eksik olduğunu gösterir. İkinci yarıyla karşılaştırmak için kelimenin ilk yarısını hatırlaması gerekir ve $m$ durum yalnızca $m$ farklı anıyı tutar. Pal'in de az durumu vardır ama kelimeyi hatırlamasına gerek yoktur: kelime şeritte kalır ve Pal onu yeniden okumak için geri yürür. Her iki yöne gidebilen ama yazamayan bir makine yine yalnızca düzenli dilleri kabul eder; bunu Rabin ve Scott, bağımsız olarak da Shepherdson 1959'da ispatladı [@rabinscott1959; @shepherdson1959]. Makinenin kazandığı şey, şeridi bellek olarak kullanmaktır ve bunun için hem dönen kafa hem de yazan kafa gerekir.
