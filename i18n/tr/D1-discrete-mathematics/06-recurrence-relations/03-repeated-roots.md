---
title: Katlı kökler
source: content/D1-discrete-mathematics/06-recurrence-relations/03-repeated-roots.md
source_hash: "de12843b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a_n = 4a_{n-1} - 4a_{n-2}$ kuralının karakteristik polinomu $x^2 - 4x + 4 = (x - 2)^2$ olup tek kökü 2'dir. $2^n$ dizisi kuralı sağlar, $b 2^n$ katları da sağlar. Ama bunlar her başlangıç değerine uyamaz: $b 2^n$ için $a_1 = 2a_0$ olur. İkinci bir çözüme ihtiyacımız var. $a_n = n 2^n$ dizisini deneyin:
$$ n 2^n - 4(n-1) 2^{n-1} + 4(n-2) 2^{n-2} = 2^n \bigl( n - 2(n - 1) + (n - 2) \bigr) = 0 . $$
Demek ki $n 2^n$ de bir çözümdür, $(b_1 + b_2 n) 2^n$ de öyledir. $a_0 = b_1$ ve $a_1 = 2b_1 + 2b_2$ olduğundan bu çözümler her başlangıç değerine uyar. Bu kısım, aynı şeyin her katlı kök için geçerli olduğunu gösterir.

## Teorem

Okul cebirinden hatırlayın: $q(r) \ne 0$ olmak üzere $p(x) = (x - r)^m q(x)$ ise $p$ polinomunun bir $r$ kökünün katlılığı $m$'dir. Karmaşık katsayılı $k$. dereceden bir polinom $x - r$ biçimindeki çarpanlara ayrılır, yani şu biçimdedir:
$$ p(x) = (x - r_1)^{m_1} (x - r_2)^{m_2} \cdots (x - r_s)^{m_s} , $$
burada $r_1, \dots, r_s$ farklı köklerdir ve katlılıklar $m_1 + \dots + m_s = k$ koşulunu sağlar. Sonraki teoremde “derecesi $m$'den küçük bir polinom” sıfır polinomu da olabilir.

::: theorem thm:repeated-roots-solution (Katlı kökler)
Karakteristik polinomunun farklı kökleri $r_1, \dots, r_s$ ve bunların katlılıkları $m_1, \dots, m_s$ olan homojen bir doğrusal indirgeme bağıntısı alın. Bir $(a_n)$ dizisi, ancak ve ancak her $q_j$'nin derecesi $m_j$'den küçük olmak üzere şu koşulu sağlayan $q_1, \dots, q_s$ polinomları varsa bir çözümdür:
$$ a_n = q_1(n) r_1^n + q_2(n) r_2^n + \dots + q_s(n) r_s^n \qquad \text{şu değerlerin her biri için: } n \ge 0 . $$
:::

::: lean thm:repeated-roots-solution
:::

Bütün kökler basitse her $q_j$ bir sabittir ve teoremden @thm:distinct-roots-solution elde edilir. $a_n = 4a_{n-1} - 4a_{n-2}$ kuralı için teorem, elle bulduğumuz $(b_1 + b_2 n) 2^n$ çözümlerini verir. $q_j$ polinomlarının, her başlangıç değeri için bir tane olmak üzere toplam $m_1 + \dots + m_s = k$ katsayısı vardır.

::: example ex:rec-double-root (Çift katlı kök)
$a_0 = 2$ ve $a_1 = 3$ olmak üzere $a_n = 6a_{n-1} - 9a_{n-2}$ bağıntısını çözün. Karakteristik polinom $x^2 - 6x + 9 = (x - 3)^2$ olur. Böylece $a_n = (b_1 + b_2 n) 3^n$ olur ve başlangıç değerleri $b_1 = 2$ ile $3(b_1 + b_2) = 3$ verir, yani $b_2 = -1$ ve $a_n = (2 - n) 3^n$ olur. Kontrol: kural $a_2 = 18 - 18 = 0$ verir, formül de öyle.
:::

::: example ex:rec-polynomial-solutions (Üç katlı 1 kökü)
$a_n = 3a_{n-1} - 3a_{n-2} + a_{n-3}$ kuralının karakteristik polinomu $x^3 - 3x^2 + 3x - 1 = (x - 1)^3$ olur. $1^n = 1$ olduğundan bu kuralın çözümleri, derecesi en çok 2 olan $q(n)$ polinomlarından ibarettir. Bir dizinin bu kurala uyduğunu ve ilk üç teriminin 1, 3 ve 6 olduğunu varsayın. O zaman bu dizi, $\binom{n+2}{2}$ üçgen sayılarının dizisidir, çünkü bu sayılar kurala uyar ve ilk terimleri aynıdır.
:::

Basit ve katlı köklü çözümleri @fig:rec-growth içindeki resim karşılaştırır. Bir $r > 1$ kökü üstel büyüme verir ve büyük olan kök kazanır. Katlı 1 kökü ise bir polinom verir; polinom, $r > 1$ olan her $r^n$ kuvvetinden daha yavaş büyür.

::: figure fig:rec-growth {fig=d1-recurrence-growth width=0.85}
2'nin kuvvetleri ölçeğinde doğrusal indirgeme bağıntılarının dört çözümü: $2^n$ (kök 2), $F_{n+1}$ (kökler $\phi$ ve $\psi$), $(n + 1)^2$ (üç katlı kök 1) ve $n + 1$ (çift katlı kök 1). Bu ölçekte bir $r^n$ geometrik dizisi eğimi $\log_2 r$ olan bir doğrudur, bir polinom ise aşağı doğru bükülür.
:::

## İspat

İspat kökleri birer birer ele alır. Bir $r$ sayısı ve bir $a = (a_n)$ dizisi için, terimleri şunlar olan diziyi $\Delta_r a$ ile gösterin:
$$ (\Delta_r a)_n = a_{n+1} - r a_n . $$
Bir $p(x) = e_0 + e_1 x + \dots + e_k x^k$ polinomu için, terimleri şunlar olan diziyi $L_p a$ ile gösterin:
$$ (L_p a)_n = e_0 a_n + e_1 a_{n+1} + \dots + e_k a_{n+k} , $$
ve $L_p a$ sıfır dizisi olduğunda $a$, $p$'ye uyar deyin. Bir dizi, ancak ve ancak $p$'ye uyuyorsa karakteristik polinomu $p$ olan homojen indirgeme bağıntısının bir çözümüdür: bu, $n$ yerine $n + k$ yazılmış @eq:rec-linear kuralıdır. Hem $\Delta_r$ hem $L_p$, dizilerin toplamlarını ve katlarını korur.

::: lemma lem:rec-peel (Bir kökü ayırmak)
$p(x) = (x - r) p_1(x)$ olsun. Her $a$ dizisi için
$$ L_p a = L_{p_1} (\Delta_r a) = \Delta_r (L_{p_1} a) . $$
Özel olarak, $a$ ancak ve ancak $\Delta_r a$ dizisi $p_1$'e uyuyorsa $p$'ye uyar.
:::

::: proof
$p_1(x) = g_0 + g_1 x + \dots + g_{k-1} x^{k-1}$ yazın. O zaman şu olur:
$$ p(x) = \sum_{i=0}^{k-1} g_i x^{i+1} - r \sum_{i=0}^{k-1} g_i x^i , $$
bu yüzden $L_p a$ dizisinin $n$. terimi $\sum_i g_i a_{n+i+1} - r \sum_i g_i a_{n+i}$ olur. Bu, $L_{p_1} (\Delta_r a)$ dizisinin $n$. terimi olan $\sum_i g_i (\Delta_r a)_{n+i}$ sayısına eşittir. Aynı zamanda $\Delta_r (L_{p_1} a)$ dizisinin $n$. terimi olan $(L_{p_1} a)_{n+1} - r (L_{p_1} a)_n$ sayısına da eşittir.
:::

::: lean lem:rec-peel
:::

Şimdi $\Delta_r$'nin, bir $q$ polinomu ve bir $s \ne 0$ sayısı için $q(n) s^n$ dizisine ne yaptığını görelim. Tanım gereğince şu olur:
$$ \Delta_r \bigl( q(n) s^n \bigr) = \bigl( s \, q(n+1) - r \, q(n) \bigr) s^n . $$ {#eq:rec-delta}

::: lemma lem:rec-step (Tek adım)
$r, s \ne 0$ ve $Q$, $d$. dereceden bir polinom olsun.

1. $s \ne r$ ise $\Delta_r$, $\deg q = d$ olan her $q(n) s^n$ dizisini $\deg Q' = d$ olan bir $Q'(n) s^n$ dizisine götürür. Her $Q(n) s^n$ dizisi, $\deg q = d$ olan bir $q(n) s^n$ dizisinin $\Delta_r$ altındaki görüntüsüdür.
2. $s = r$ ise $\Delta_r$, $\deg q = d$ olan her $q(n) r^n$ dizisini $\deg Q' < d$ olan bir $Q'(n) r^n$ dizisine götürür. Her $Q(n) r^n$ dizisi, $\deg q = d + 1$ olan bir $q(n) r^n$ dizisinin $\Delta_r$ altındaki görüntüsüdür.
:::

::: proof
$q$'nun baş terimi $c n^d$ olsun. @eq:rec-delta gereğince $Q'(n) = s q(n+1) - r q(n)$ olmak üzere $\Delta_r (q(n) s^n) = Q'(n) s^n$ olur. Binom teoremi gereğince $q(n+1)$'in baş terimi de $c n^d$'dir.

1. $s \ne r$ ise $Q'$ polinomunun baş terimi $(s - r) c n^d \ne 0$ olur, yani $\deg Q' = d$ olur. İkinci iddia için $d$ üzerinden güçlü tümevarım kullanırız. $Q$ polinomunun baş terimi $e n^d$ olsun ve $q_0(n) = \frac{e}{s - r} n^d$ alın. O zaman $\Delta_r (q_0(n) s^n) = Q_0(n) s^n$ olur ve $Q_0$ polinomunun baş terimi $Q$'nunkiyle aynıdır. Dolayısıyla $Q - Q_0$'ın derecesi $d$'den küçüktür ya da $Q - Q_0$ sıfırdır. Tümevarım hipotezi gereğince $(Q - Q_0)(n) s^n$ dizisi, $\deg q_1 < d$ olan bir $q_1(n) s^n$ dizisinin $\Delta_r$ altındaki görüntüsüdür. $\Delta_r$ toplamları koruduğundan $q = q_0 + q_1$ işe yarar.
2. $s = r$ ise $Q'(n) = r \bigl( q(n+1) - q(n) \bigr)$ olur ve $c n^d$ terimleri birbirini götürür. Böylece $\deg Q' < d$ olur. İkinci iddia için $(n+1)^{d+1} - n^{d+1}$ polinomunun baş terimi $(d + 1) n^d$'dir. Bu yüzden $q_0(n) = \frac{e}{(d+1) r} n^{d+1}$, baş terimi $e n^d$ olan bir $Q_0$ verir ve tümevarım madde 1'deki gibi sürer.
:::

::: lean lem:rec-step
:::

::: proof (Katlı kökler teoreminin ispatı)
$k$ mertebesi üzerinden tümevarım kullanıyoruz. $k = 1$ için kural $a_{n+1} = r_1 a_n$ olur, çözümleri $a_0 r_1^n$ dizileridir ve teorem geçerlidir. $k \ge 2$ olsun ve $r = r_s$ olmak üzere $p(x) = (x - r) p_1(x)$ yazın. $p_1$ polinomunun kökleri ve katlılıkları $p$'ninkilerle aynıdır; yalnızca $r$'nin katlılığı $m_s - 1$ olur ve $m_s = 1$ ise $r$ kök olmaktan çıkar. Tümevarım hipotezi gereğince teorem $p_1$ için geçerlidir.

$\deg q_j < m_j$ olmak üzere $a_n = \sum_j q_j(n) r_j^n$ olsun. @lem:rec-step gereğince $\Delta_r a = \sum_j Q_j(n) r_j^n$ olur; burada $j < s$ için $\deg Q_j < m_j$ ve $\deg Q_s < m_s - 1$'dir. $p_1$ için teorem gereğince $\Delta_r a$ dizisi $p_1$'e uyar, @lem:rec-peel gereğince de $a$ dizisi $p$'ye uyar.

Tersine, $a$ dizisi $p$'ye uysun. @lem:rec-peel gereğince $\Delta_r a$ dizisi $p_1$'e uyar, dolayısıyla yukarıda belirtilen derecelerle $\Delta_r a = \sum_j Q_j(n) r_j^n$ olur. @lem:rec-step gereğince $\Delta_r u = \Delta_r a$ olan, $j < s$ için $\deg q_j = \deg Q_j < m_j$ ve $\deg q_s \le \deg Q_s + 1 < m_s$ koşullarını sağlayan bir $u_n = \sum_j q_j(n) r_j^n$ dizisi vardır. O zaman $\Delta_r (a - u) = 0$ olur, yani her $n$ için $a_{n+1} - u_{n+1} = r (a_n - u_n)$ olur. Dolayısıyla $c = a_0 - u_0$ olmak üzere $a_n - u_n = c r^n$ olur. Böylece $a_n = u_n + c r^n$ elde edilir ve bu, teoremin biçimindedir: $c$'yi $q_s$ polinomunun sabit terimine ekleyin.
:::

Bu ispat, @thm:distinct-roots-solution teoreminin her $k$ mertebesi için ispatını da tamamlar. A1 Doğrusal Cebir'in diliyle, çözümler $k$ boyutlu bir vektör uzayı oluşturur ve $i < m_j$ olan $n^i r_j^n$ dizileri bir tabandır. Bölüm 7 aynı formülleri başka bir yolla, üreteç fonksiyonlar ve basit kesirlerle bulur.

::: check chk:rec-repeated
1. $a_0 = 0$ ve $a_1 = 2$ olmak üzere $a_n = 4a_{n-1} - 4a_{n-2}$ bağıntısının çözümünü bulun.
2. Bir indirgeme bağıntısının karakteristik polinomu $(x - 1)^2 (x + 2)$ olsun. Çözümlerinin biçimini yazın.
3. $a_n = n^2 2^n$, $a_n = 4a_{n-1} - 4a_{n-2}$ bağıntısının bir çözümü müdür?
:::
