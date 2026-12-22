---
title: "Delikleri saymak"
source: content/G5-algebraic-topology/06-singular-homology/01-shom-examples.md
source_hash: "a1df90a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Euler, $V$ köşesi, $E$ ayrıtı ve $F$ yüzü olan her dışbükey çokyüzlü için $V - E + F = 2$ olduğunu buldu. Yüzlere bölünmüş bir simitte aynı sayım $0$ verir. Bu kısım bunun nedenini arar ve onu yüzey üzerindeki, sınır olan ve olmayan kapalı eğrilerde bulur.

## Euler'in sayımı

Küpün $8$ köşesi, $12$ ayrıtı ve $6$ yüzü vardır ve $8 - 12 + 6 = 2$'dir. Dörtyüzlü için $4 - 6 + 4 = 2$, sekizyüzlü için $6 - 12 + 8 = 2$ olur. Bu yüzeylerin her biri, çokgenlere bölünmüş bir küredir.

Bölüm 5 simidi $7$ köşeli ve $21$ ayrıtlı $14$ üçgene böldü (@fig:cw-triangulation). Burada $7 - 21 + 14 = 0$'dır. $a b a^{-1} b^{-1}$ kelimesiyle kare, simidi bir köşe, iki ayrıt ve bir yüzle verir ve yine $1 - 2 + 1 = 0$ olur. Demek ki sayım, bölme biçimine bağlı değildir. Yüzeye bağlıdır ve bir delik onu $2$ değiştirir.

Bir ayrıtın ortasına bir köşe eklediğimizde de sayım değişir, ama yalnızca birbirini götüren bir biçimde. Yeni köşe $V$'ye $1$ ekler ve ayrıt iki ayrıt olur; bu da $E$'ye $1$ ekler. Bir yüzü boydan boya geçen yeni bir ayrıt $E$'ye $1$ ekler ve yüzü ikiye böler; bu da $F$'ye $1$ ekler. Euler'in sayımı böyle her hamleden sonra aynı kalır. Bu bir kontroldür, ispat değildir: bir yüzeyin iki bölünüşünün, bu hamlelerle elde edilen ortak bir incelmesinin olması apaçık değildir. Kısım 6.7 nedeni homolojiyle verir.

## Sınır olan eğriler

Bir küre üzerinde, kendini kesmeyen her kapalı eğri yüzeyi iki parçaya böler ve her iki parçanın da kenarıdır. Bir simitte bu geçerli değildir. @fig:shom-opening içindeki $z_2$ eğrisi tüpün çevresinde bir kez dolanır. Simidi onun boyunca kesersek bir tüp elde ederiz ve tüp bağlantılıdır. Demek ki $z_2$ yüzeyin hiçbir parçasının kenarı değildir. Aynı şekildeki küçük $z_1$ eğrisi bir diskin kenarıdır.

Riemann yüzeyleri ölçmek için böyle eğriler kullandı. Bir yüzeyin, parçalara ayrılmadan önce izin verdiği kesimleri saydı. Kapalı bir yüzeyin ilk kesimi kapalı bir eğridir ve sonraki her kesim bir kenardan bir kenara gider. Küre hiçbir kesime izin vermez. Simit iki kesime izin verir: tüpün çevresindeki kesim bir tüp bırakır ve tüp boyunca bir kenar çemberinden ötekine giden bir kesim bir kare bırakır. Riemann, $n$ kesime izin veren bir yüzeye $(n+1)$ kat bağlantılı dedi, dolayısıyla simit üç kat bağlantılıdır.

## Zincirler ve çevrimler

Poincaré bu sayımı cebire dönüştürdü. Simidi, tek köşesi $v$, üç ayrıtı $a$, $b$ ve $c$, iki üçgeni $\sigma$ ve $\tau$ olan, @fig:shom-torus-delta içindeki kare olarak yazın. Her ayrıtın bir oku, her üçgenin köşelerinin bir sırası vardır. Bir $1$-zincir, tam sayı katsayılı bir $x a + y b + z c$ biçimsel toplamıdır. Bir ayrıtın sınırı, bitişi eksi başlangıcıdır, dolayısıyla burada her ayrıtın sınırı $v - v = 0$'dır.

Bir üçgenin sınırı üç ayrıtının toplamıdır; her ayrıtın işareti, oku üçgenin sırasıyla uyuşuyorsa $+1$, uyuşmuyorsa $-1$'dir. Kısım 6.3 şunu hesaplar:
$$ \partial \sigma = a + b - c , \qquad \partial \tau = a + b - c . $$
Demek ki $\sigma - \tau$ zincirinin sınırı $0$'dır. İki üçgeni bütün simittir ve her ayrıtın iki kopyası birbirini götürür. Sınırı $0$ olan bir $1$-zincir bir çevrimdir ve bir $2$-zincirin sınırı bir sınırdır. $a$ ayrıtı bir çevrimdir, çünkü iki ucu da $v$ köşesidir. Bir sınır değildir, çünkü her $m \, \partial \sigma + n \, \partial \tau$ sınırında $a$ ile $b$'nin katsayıları eşittir.

Çevrimlerin sınırlara göre bölüm grubu şudur:
$$ \frac{\mathbb{Z} a \oplus \mathbb{Z} b \oplus \mathbb{Z} c}{\mathbb{Z} (a + b - c)} \cong \mathbb{Z}^2 , $$
burada $a$ ve $b$'nin sınıfları bir tabandır. Bu, $H_1(T^2)$ grubudur. $2$ olan rankı, hiçbir şeyi sınırlamayan iki bağımsız eğriyi sayar: tüpün çevresindeki eğri ve delikten geçen eğri. $2$ boyutunda çevrimler $\sigma - \tau$'nun katlarıdır ve hiç sınır yoktur, dolayısıyla $H_2(T^2) \cong \mathbb{Z}$'dir. $0$ boyutunda her köşe bir çevrimdir ve hiçbir şey sınır değildir, dolayısıyla $H_0(T^2) \cong \mathbb{Z}$'dir.

Şimdi $V - E + F = 1 - 3 + 2 = 0$ ve $1 - 2 + 1 = 0$'dır; ikinci toplam $\operatorname{rank} H_0 - \operatorname{rank} H_1 + \operatorname{rank} H_2$'dir. Kısım 6.7 iki toplamın her zaman eşit olduğunu ispatlar. Bu, Euler'in sayımını açıklar: sayım, homoloji gruplarının ranklarının alterne toplamıdır ve bu gruplar bölme biçimine değil, uzaya bağlıdır.

## Çizgeler

Bir çizge için homoloji, bağımsız çevrimlerin sayımıdır. İki köşesi $u$ ve $w$, üç ayrıtı $e_1$, $e_2$, $e_3$ olan ve her ayrıtı $u$'dan $w$'ye giden teta çizgesini alın. $x_1 e_1 + x_2 e_2 + x_3 e_3$ $1$-zincirinin sınırı $(x_1 + x_2 + x_3)(w - u)$'dur. Demek ki çevrimler, $x_1 + x_2 + x_3 = 0$ olan zincirlerdir; bunlar, tabanı $e_1 - e_2$ ve $e_2 - e_3$ olan bir serbest gruptur. Bir çizgenin $2$-hücresi yoktur, dolayısıyla $1$ boyutunda hiç sınır yoktur ve $H_1 \cong \mathbb{Z}^2$'dir. İki taban çevrimi, sekiz şekline homotopi denk olan teta çizgesinin iki ilmeğidir.

Her bağlantılı sonlu çizge için çevrimler, rankı $E - V + 1$ olan bir serbest grup oluşturur. Bu sayı, bir maksimal ağacın dışındaki ayrıtların sayısı ve çizgenin serbest $\pi_1$ grubunun rankıdır (@thm:svk-graph-free). $H_1$ grubu, bu serbest grubun $\mathbb{Z}^{E - V + 1}$ değişmelileştirmesidir. Kısım 6.6 bu ilişkiyi her yol bağlantılı uzay için ispatlar.

## Plan

Homoloji her boyuttaki delikleri sayar. $H_0$ grubu uzayın parçalarını, $H_1$ hiçbir şeyi sınırlamayan kapalı eğrileri, $H_2$ ise uzayın içindeki, hiçbir şeyi sınırlamayan kapalı yüzeyleri sayar. Bölümün geri kalanı bunu iki yolla kesinleştirir. Simpleksel homoloji, uzayın simplekslere sabit bir bölünüşüyle çalışır ve sonlu bir hesap verir. Tekil homoloji, simplekslerden uzaya giden bütün dönüşümlerle çalışır. Tanımı gereği uzayın bir değişmezidir, ama sonsuzdur. Bölüm 7 ikisinin aynı olduğunu ispatlar.

::: check chk:shom-examples
1. $12$ köşesi, $30$ ayrıtı ve $20$ yüzü olan yirmiyüzlü için $V - E + F$'yi hesaplayın.
2. Bu kısmın simidinde $a + b$ bir sınır mıdır? $a + b - c$ bir sınır mıdır?
3. Bağlantılı bir çizgenin $10$ köşesi ve $14$ ayrıtı var. $1$-çevrimlerinin grubunun rankı nedir?
:::
