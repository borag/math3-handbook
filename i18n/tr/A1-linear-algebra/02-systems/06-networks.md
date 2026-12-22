---
title: Ağlar ve denge denklemleri
source: content/A1-linear-algebra/02-systems/06-networks.md
source_hash: "0f567662"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğrusal denklem sistemleri, bir nicelik korunduğunda ortaya çıkar: tellerin birleşim noktasındaki elektrik yükü, bir kavşaktaki arabalar, bir kimyasal tepkimedeki atomlar. Her durumda bir yasa, içeri akanın dışarı akana eşit olduğunu söyler ve yasanın geçerli olduğu her yer bir doğrusal denklem verir. Bu kısım böyle üç sistem kurar ve bunları @sec:row-reduction kısmındaki yöntemlerle çözer. Her seferinde rank bize ağ hakkında bir şey söyler.

## Bir devredeki akımlar

@fig:circuit iki pilli ve üç dirençli bir elektrik devresini gösteriyor. Bilinmeyenler, üç koldaki akımlardır: $I_1$, $I_2$ ve $I_3$, amper cinsinden ve okların yönleriyle. Negatif bir akım okuna ters yönde akar. İki yasa akımları belirler. Ohm yasası, $R$ ohm'luk bir dirençten geçen $I$ akımının direnç boyunca gerilimi $RI$ volt düşürdüğünü söyler. Diğer ikisini Kirchhoff 1845'te ortaya koydu [@kirchhoff1845]. Akım yasası: her birleşim noktasında içeri akan akımların toplamı dışarı akan akımların toplamına eşittir. Gerilim yasası: her kapalı çevrimde pillerin gerilimlerinin toplamı, dirençler üzerindeki düşmelerin toplamına eşittir.

::: figure fig:circuit {fig=a1-circuit width=0.55}
İki pilli bir devre. $I_1$, $I_2$, $I_3$ akımları pozitif olduklarında okların yönünde akar. $A$ ve $B$ birleşim noktaları akım yasasını, sol ve sağ çevrimler gerilim yasasını verir.
:::

$A$ noktasında $I_1$ ve $I_3$ akımları içeri, $I_2$ dışarı akar, yani $I_1 + I_3 = I_2$. Sol çevrimde 14 voltluk pil $I_1$'i 2 ohm'dan, $I_2$'yi 4 ohm'dan geçirir, yani $2I_1 + 4I_2 = 14$. Sağ çevrimde 6 voltluk pil $I_3$'ü 2 ohm'dan, $I_2$'yi 4 ohm'dan geçirir, yani $2I_3 + 4I_2 = 6$. Sistem ve indirgenmesi şöyledir:

$$ \left[\begin{array}{rrr|r} 1 & -1 & 1 & 0 \\ 2 & 4 & 0 & 14 \\ 0 & 4 & 2 & 6 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & -1 & 1 & 0 \\ 0 & 6 & -2 & 14 \\ 0 & 4 & 2 & 6 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & -1 & 1 & 0 \\ 0 & 6 & -2 & 14 \\ 0 & 0 & 10 & -10 \end{array}\right], $$

önce $R_2 \to R_2 - 2R_1$, sonra $R_3 \to 3R_3 - 2R_2$ ile, @ex:nine-chapters içindeki kesirsiz biçimde. Geriye doğru yerine koyma ile $I_3 = -1$ bulunur, sonra $6I_2 = 14 + 2I_3 = 12$, yani $I_2 = 2$, sonra $I_1 = I_2 - I_3 = 3$. Akımlar sol kolda yukarı doğru 3 A, ortada aşağı doğru 2 A ve sağ kolda aşağı doğru 1 A'dir. Eksi işareti, sağ koldaki akımın okuna ters yönde aktığını söyler; yani soldaki daha güçlü pil sağdaki daha zayıf pili şarj ediyor.

Kullandığımızdan daha fazla yasa var. $B$ noktası $I_2 = I_1 + I_3$ denklemini verir ve bu, $A$ noktasının denklemiyle aynıdır. İki pili de saran dış çevrim $2I_1 - 2I_3 = 14 - 6 = 8$ verir ve bu, sol çevrim denklemi eksi sağ çevrim denklemidir. Beş denklemin hepsini tek bir genişletilmiş matris içine koyarsak, satır indirgeme fazladan satırları sıfır satırlara çevirir ve rank 3 kalır. Kirchhoff yasaları her zaman böyle bağımlı denklemler üretir ve rank, bunların kaçının bilgi taşıdığını sayar.

## Bir sokak ızgarasındaki trafik

@fig:traffic-network, $A$, $B$, $C$, $D$ kavşaklarıyla bir bloğun çevresindeki dört tek yönlü sokağı gösteriyor. Sayılar, bloğun kenarlarında ölçülen ve bloğa giren ya da bloktan çıkan saatlik araba sayılarıdır. Bloğun içindeki $x_1, x_2, x_3, x_4$ akışları ölçülmedi. Her kavşağa gelen arabalar oradan çıkmalıdır, bu yüzden her kavşak bir denklem verir:

$$ \begin{aligned} A&: & 500 + x_4 &= 300 + x_1 \\ B&: & 200 + x_1 &= 600 + x_2 \\ C&: & 400 + x_2 &= 300 + x_3 \\ D&: & 300 + x_3 &= 200 + x_4 \end{aligned} $$

::: figure fig:traffic-network {fig=a1-traffic-network width=0.55}
Bir bloğun çevresinde dört tek yönlü sokak. Dıştaki sayılar ölçülen saatlik araba sayılarıdır; bloğun içindeki $x_1$'den $x_4$'e kadarki akışlar bilinmeyenlerdir. Her kavşakta gelen arabalar giden arabalara eşittir.
:::

Bilinmeyenleri sola taşımak $x_1 - x_4 = 200$, $x_1 - x_2 = 400$, $-x_2 + x_3 = 100$ ve $-x_3 + x_4 = 100$ verir. Satır indirgeme $R_2 \to R_2 - R_1$, $R_2 \to -R_2$, $R_3 \to R_3 + R_2$ ve $R_4 \to R_4 + R_3$ işlemlerini uygular:

$$ \left[\begin{array}{rrrr|r} 1 & 0 & 0 & -1 & 200 \\ 1 & -1 & 0 & 0 & 400 \\ 0 & -1 & 1 & 0 & 100 \\ 0 & 0 & -1 & 1 & 100 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 0 & 0 & -1 & 200 \\ 0 & 1 & 0 & -1 & -200 \\ 0 & 0 & 1 & -1 & -100 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right]. $$

Rank 3'tür ve $x_4$ serbesttir. $x_4 = t$ alınırsa genel çözüm şudur:

$$ \mathbf{x} = \begin{bmatrix} 200 \\ -200 \\ -100 \\ 0 \end{bmatrix} + t \begin{bmatrix} 1 \\ 1 \\ 1 \\ 1 \end{bmatrix}. $$

$(1, 1, 1, 1)$ temel çözümü, bloğun çevresinde durmadan dönen bir araba akımıdır. Bunu bir akışa eklemek hiçbir kavşağı değiştirmez, bu yüzden kenarlardaki sayılar onu göremez ve dört denklem akışları belirleyemez. Sıfır satırın da bir anlamı vardır: dört denklemin toplamı $0 = 0$ olur, çünkü bloğa giren saatte 1400 araba, bloktan çıkan 1400 arabaya eşittir. Kenarlardaki sayılar dengelenmeseydi son satır $c \ne 0$ olmak üzere $(0, 0, 0, 0 \mid c)$ olurdu ve sistem tutarsız olurdu; bu bir sayım hatasının işaretidir.

Sokaklar tek yönlüdür, bu yüzden akışlar negatif olamaz. İkinci eleman olan $t - 200$, $t \ge 200$ koşulunu zorlar: sürücüler ne karar verirse versin, $D$'den $A$'ya giden sokağı saatte en az 200 araba kullanmalıdır. Doğrusal cebir genel çözümü verir ve problemin koşulları onun anlamlı olan kısmını ayırır. Bu türden eşitsizliklerle çözme, doğrusal programlamanın konusudur ve C4 Optimizasyon cildinde yer alır.

## Bir kimyasal denklemi denkleştirmek

Propan, oksijen içinde yanarak karbon dioksit ve suya dönüşür. Denkleştirilmiş bir denklemde her elementin atom sayısı iki yanda aynıdır:

$$ x_1\,\mathrm{C_3H_8} + x_2\,\mathrm{O_2} \longrightarrow x_3\,\mathrm{CO_2} + x_4\,\mathrm{H_2O}. $$

Her elementi sayın. Karbon: $3x_1 = x_3$. Hidrojen: $8x_1 = 2x_4$. Oksijen: $2x_2 = 2x_3 + x_4$. Bu, dört bilinmeyenli üç denklemden oluşan bir homojen sistemdir:

$$ \begin{bmatrix} 3 & 0 & -1 & 0 \\ 8 & 0 & 0 & -2 \\ 0 & 2 & -2 & -1 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \end{bmatrix} = \mathbf{0}, $$

ve @cor:more-unknowns, hiçbir şey hesaplamadan önce $\mathbf{0}$'dan başka bir çözüm vaat eder. Onu bulmak için $R_2 \to 3R_2 - 8R_1$ işlemini uygulayın, bu $(0, 0, 8, -6)$ verir, sonra 2. ve 3. satırların yerini değiştirin:

$$ \begin{bmatrix} 3 & 0 & -1 & 0 \\ 0 & 2 & -2 & -1 \\ 0 & 0 & 8 & -6 \end{bmatrix}. $$

Bu, pivotları 1., 2. ve 3. sütunlarda olan bir basamak biçimidir, bu yüzden $x_4$ serbesttir. $x_4 = t$ alın. O zaman $8x_3 = 6t$, $2x_2 = 2x_3 + t$ ve $3x_1 = x_3$ denklemleri $x_3 = \frac{3}{4}t$, $x_2 = \frac{5}{4}t$ ve $x_1 = \frac{1}{4}t$ verir. Kimyacılar en küçük doğal sayıları ister, bu yüzden $t = 4$:

$$ \mathrm{C_3H_8} + 5\,\mathrm{O_2} \longrightarrow 3\,\mathrm{CO_2} + 4\,\mathrm{H_2O}. $$

Atomları kontrol edin: her yanda 3 karbon, 8 hidrojen ve 10 oksijen var. Denklemin denkleştirilmiş her biçimi bunun bir katıdır, çünkü rank 3'tür ve tek bir temel çözüm vardır. Matrisinin iki serbest değişkeni olan bir tepkime, birbirine karışmış iki tepkime olurdu ve denkleştirilmesi atomlarla belirlenemezdi.

Go paketinin testi, bu kısımdaki üç sistemin indirgenmiş biçimlerini hem kesin aritmetikle hem de kayan noktalı aritmetikle kontrol eder.

::: pitfall pit:sign-convention
Bir devredeki ya da bir ağdaki her okun yönü, çözmeden önce yapılan bir seçimdir ve denklemler ona uymalıdır. Negatif çıkan bir akım hata değildir; ters yönde akar. Bir okun yönünü yarı yolda, yalnız bir denklemde değiştirip diğerlerinde değiştirmemek hatadır.
:::

::: pitfall pit:negative-balance
Denkleştirme sisteminin çözümü, $t$ negatifse negatif elemanlar içerebilir ve negatif sayıda molekülün anlamı yoktur. $t$'yi, bütün elemanlar pozitif tam sayı olacak şekilde seçin. Hiçbir $t$ seçimi bunu sağlamıyorsa, yazıldığı biçimiyle tepkime gerçekleşemez.
:::

::: check chk:networks
1. @fig:circuit içindeki dış çevrim hangi denklemi verir ve bu neden çözümü değiştirmez?
2. @fig:traffic-network içinde $D$'den $A$'ya giden sokak kapalıdır, yani $x_4 = 0$. Ölçülen sayılar yine de doğru olabilir mi?
3. $x_1\,\mathrm{H_2} + x_2\,\mathrm{O_2} \to x_3\,\mathrm{H_2O}$ denklemini denkleştirin.
4. Bir tepkimede 3 elementten oluşan 5 madde var. Denkleştirme sisteminin neden sıfırdan farklı bir çözümü vardır?
:::
