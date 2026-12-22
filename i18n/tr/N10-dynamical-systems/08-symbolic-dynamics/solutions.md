---
title: Çözümler
source: content/N10-dynamical-systems/08-symbolic-dynamics/solutions.md
source_hash: "44a77cb7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:symb-sequences
1. Diziler $2$ ve $3$ yerlerinde farklıdır, bu yüzden $d(s, t) = \frac14 + \frac18 = \frac38$.
2. $\frac14$ yarıçapı $2^{-(3-1)}$ değerine eşittir, bu yüzden @prop:symb-cylinders gereğince yuvar $[101]$ silindirinin içinde kalır.
3. Küme $[00] \cup [11]$ biçimindedir, yani iki silindirin birleşimidir, bu yüzden açıktır. Tümleyeni $[01] \cup [10]$ de açıktır, bu yüzden küme aynı zamanda kapalıdır.
:::

::: answer chk:symb-shift
1. Sekiz nokta, uzunluğu $3$ olan $w$ kelimeleri için $\overline{w}$ dizileridir. Yörüngeler $\{ \overline{0} \}$, $\{ \overline{1} \}$, $\{ \overline{001}, \overline{010}, \overline{100} \}$ ve $\{ \overline{011}, \overline{110}, \overline{101} \}$ kümeleridir.
2. Ters görüntüler $0\overline{0} = \overline{0}$, $1\overline{0}$ ve $2\overline{0}$ dizileridir.
3. Dizi $0\,1\,0\,0\,0\,1\,1\,0\,1\,1 \ldots$ ile başlar, yerler $0$'dan sayılır. İlk $11$, $5$ numaralı yerde, $01\, 10$ kelimelerinin içinde başlar, bu yüzden $k = 5$.
:::

::: answer chk:symb-sft
1. Matris $J - I$ matrisidir, köşegeninde $0$, başka yerlerde $1$ vardır. $\operatorname{tr}(J - I) = 0$ olduğu için sabit nokta yoktur.
2. $\operatorname{tr} B^3 = 4$ ve noktalar $\overline{0}$, $\overline{012}$, $\overline{120}$ ve $\overline{201}$ dizileridir.
3. Küme kapalı değildir: $0^k 1 1 \overline{0}$ noktaları kümenin içindedir ve $\overline{0}$ noktasına yakınsar, ama $\overline{0}$ kümede değildir. Küme kendi içine de dönüşmez, çünkü $\sigma(1 1 \overline{0}) = 1 \overline{0}$.
:::

::: answer chk:symb-perron
1. Özdeğerler $2$ ve $0$ olduğundan $\lambda = 2$. Her kelimeye izin verilir ve $W_n = 2^n$.
2. Hayır. $0$ sembolünden sonra $0$ gelebilir, $0$ ve $1$ sembollerinden sonra $1$ gelebilir, ama $1$'den sonra hiçbir zaman $0$ gelmez. Bu yüzden $\Sigma_A$, $\overline{0}$ noktasından ve her $k \ge 0$ için $0^k \overline{1}$ noktalarından oluşur. $[1]$ kümesinin hiçbir noktası $[0]$ kümesine gönderilmez ve $A$ indirgenebilirdir.
3. $W_{21} \approx \varphi \cdot 17\,711 = 28\,657.0$ ve gerçekte $W_{21} = F_{23} = 28\,657$.
:::

::: answer chk:symb-logistic
1. $1 - 4/\mu = \frac19$ olduğundan $a = (1 - \frac13)/2 = \frac13$ ve $1 - a = \frac23$.
2. $\overline{0}$ güzergâhı $0$ sabit noktasına, $\overline{1}$ güzergâhı ise $I_1$ içindeki $1 - 1/\mu$ sabit noktasına aittir.
3. Eşleniklik ve @thm:symb-shift gereğince $f^4(x) = x$ koşulunu sağlayan $2^4 = 16$ nokta vardır. Bunların $2^2 = 4$ tanesi $f^2(x) = x$ koşulunu sağlar, yani $12$ noktanın asal periyodu $4$'tür.
:::

::: answer chk:symb-markov
1. İkili düzende $\pi(\overline{01}) = 0.0101\ldots$ ve bu $\frac13$'e eşittir. Sonra $D(\frac13) = \frac23 = 0.1010\ldots = \pi(\overline{10})$.
2. Hayır. Çadır dönüşümü, tepe noktası $\frac12$'yi içeren $[\frac13, 1]$ aralığında monoton değildir ve $T(\frac13) = \frac23$ noktalar arasında yer almaz.
3. $M^2$ matrisinin köşegeni $2, 1, 2$ olduğundan $\operatorname{tr} M^2 = 5$. Kapalı yürüyüşler şu kodları verir: $0$ noktası için $\overline{1}$, $\{ \frac25, \frac45 \}$ yörüngesi için $\overline{13}$ ve $\overline{31}$, ve ikisi de $\frac23$ noktasını kodlayan $\overline{23}$ ile $\overline{32}$. Böylece beş kod, $T^2(x) = x$ koşulunu sağlayan dört noktayı adlandırır.
:::

::: answer chk:symb-zeta
1. $\Sigma_A$ kümesinin iki noktası vardır: $\overline{01}$ ve $\overline{10}$. Bu yüzden $n$ tek sayıyken $N_n = 0$, çift sayıyken $N_n = 2$. Tanım $\exp(\sum_k t^{2k}/k) = 1/(1 - t^2)$ verir ve $\det(I - tA) = 1 - t^2$.
2. Burada $N_n = 3^n$, yani $N_1 = 3$ ve $N_2 = 9$. Asal periyodu $2$ olan $9 - 3 = 6$ nokta vardır.
3. Katsayılar $1, 1, 1$ değerleridir. $B$ kaydırmasının bir sabit noktası $\overline{0}$ vardır ve $N_2 = 1$ olduğundan uzunluğu $2$ olan yörünge yoktur. Bu yüzden yörünge uzunluklarının toplamları yalnızca şunlardır: $t^0$ için boş toplam, $t^1$ için $\overline{0}$ ve $t^2$ için iki kez $\overline{0}$.
:::

## Alıştırmalar

::: solution exr:symb-distance
1. $s = 0101\ldots$ ve $t$ tek numaralı yerlerde farklıdır, bu yüzden $d(s, t) = \frac12 + \frac18 + \cdots = \frac23$. $t$ ve $r$ dizileri her $i \ge 1$ yerinde farklıdır, bu yüzden $d(t, r) = 1$. $s$ ve $r$ dizileri çift numaralı $i \ge 2$ yerlerinde farklıdır, bu yüzden $d(s, r) = \frac14 + \frac1{16} + \cdots = \frac13$. $d(t, r) \le d(t, s) + d(s, r)$ üçgen eşitsizliği eşitlikle sağlanır, diğer ikisi kesindir.
2. $r$ ve $s$, $0$ ve $1$ numaralı yerlerde aynıdır, $2$ numaralı yerde farklıdır, yani $n = 2$. $2$ numaralı yerdeki ilk fark $\frac14 \le d(s, r) \le \frac12$ verir ve $\frac13$ bu aralıktadır.
3. $\beta$ dönüşümü birebir örtendir ve tersi ikili basamakları ikişer ikişer okur. $s$ ve $t$ ilk $n$ sembolde aynıysa $\beta(s)$ ve $\beta(t)$ ilk $2n$ sembolde aynıdır. Tersine, $2n$ sembolde aynı olmak $n$ sembolde aynı olmayı verir. @prop:symb-cylinders gereğince hem $\beta$ hem $\beta^{-1}$ süreklidir.
:::

::: solution exr:symb-period-three
1. Noktalar, uzunluğu $3$ olan $w$ kelimeleri için $\overline{w}$ olan sekiz dizidir ve @chk:symb-shift içindeki dört yörüngede yer alır.
2. $\pi(\overline{0}) = 0$ ve $\pi(\overline{1}) = 0.111\ldots = 1 \equiv 0$. Diğerleri $\pi(\overline{001}) = \frac17$, $\pi(\overline{010}) = \frac27$, $\pi(\overline{100}) = \frac47$, $\pi(\overline{011}) = \frac37$, $\pi(\overline{110}) = \frac67$ ve $\pi(\overline{101}) = \frac57$ verir. Bunlar @prop:orb-doubling-periodic içindeki $2^3 - 1 = 7$ tane $\frac{k}{7}$ noktasıdır. Yalnızca yedi tanedir, çünkü kaydırmanın iki sabit noktası da $0$'a gider.
3. $\Sigma_3$ kümesinde $\sigma^3(s) = s$ koşulunu sağlayan $27$ nokta vardır ve bunların $3$ tanesi sabittir. Yani $24$ noktanın asal periyodu $3$'tür ve bunlar $8$ yörüngede yer alır.
:::

::: solution exr:symb-golden-trace
1. $A^2 = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$, $A^4 = \begin{bmatrix} 5 & 3 \\ 3 & 2 \end{bmatrix}$ ve $A^5 = \begin{bmatrix} 8 & 5 \\ 5 & 3 \end{bmatrix}$, bu yüzden $\operatorname{tr} A^5 = 11$.
2. Noktalar, uzunluğu $5$ olan ve yan yana iki $1$ içermeyen devirli $w$ kelimeleri için $\overline{w}$ dizileridir. Bunlar $00000$; bir tane $1$ içeren beş kelime, yani $10000$ ile $00001$ arasındakiler; ve iki tane $1$ içeren beş kelime, yani $10100$, $01010$, $00101$, $10010$ ve $01001$ kelimeleridir. Uzunluğu $5$ olan bir devir üzerine, ikisi komşu olmadan üç tane $1$ yerleştirilemez.
3. $A$ matrisinin özdeğerleri $\varphi$ ve $-1/\varphi$ değerleridir ve $A^n$ matrisinin izi, bu özdeğerlerin $n$-inci kuvvetlerinin toplamıdır. $n = 5$ için $\varphi^5 = 11.0902$ ve $(-1/\varphi)^5 = -0.0902$.
:::

::: solution exr:symb-prime-six
1. $N_d = 2^d$ ile $P_6 = N_6 - N_3 - N_2 + N_1 = 64 - 8 - 4 + 2 = 54$ ve bu noktalar $54/6 = 9$ yörüngede yer alır.
2. $N_d = \operatorname{tr} A^d$ ile, yani $1, 3, 4, \ldots, 18$ Lucas sayılarıyla, $P_6 = 18 - 4 - 3 + 1 = 12$ ve bu noktalar $2$ yörüngede yer alır. Bunlar $\overline{000001}$ ve $\overline{000101}$ yörüngeleridir; uzunluğu $6$ olan, $11$ içermeyen ve tekrar olmayan devirli kelimelerdir.
3. Asal periyodu $n$ olan her yörüngenin $n$ noktası vardır, bu yüzden yörünge sayısı $P_n / n$ olur ve @eq:orb-divisor-sum formülü verir. Bir $\{ \overline{w}, \overline{\sigma w}, \ldots \}$ yörüngesi, $w$ kelimesinin dönmelerinin kümesidir, yani bir kolyedir. Asal periyot, ancak ve ancak $w$ daha kısa bir kelimenin tekrarı değilse $n$'dir.
:::

::: solution exr:symb-not-mixing
1. Çizgenin $0 \to 1$, $1 \to 0$, $0 \to 2$ ve $2 \to 0$ ayrıtları vardır. Her köşe, diğer her köşeye $0$ üzerinden ulaşır, bu yüzden $A$ indirgenemezdir. Her ayrıt $0$ köşesini $\{ 1, 2 \}$ kümesine bağlar, bu yüzden yürüyüşler $0$ ile $\{ 1, 2 \}$ arasında dönüşümlü gider. $0$'dan başlayan, uzunluğu tek sayı olan bir yürüyüş $\{ 1, 2 \}$ içinde biter, yani $n$ tek sayıyken $(A^n)_{00} = 0$ ve $A$'nın hiçbir kuvveti pozitif değildir.
2. Madde 1'den, kapalı yürüyüşlerin uzunluğu çifttir. $A^2$ matrisinin blokları $2$ ve $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ olduğundan $A^{2k}$ matrisinin blokları $2^k$ ve $2^{k-1} \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ olur ve izi $2^k + 2^k = 2^{k+1}$ eder.
3. Geçişlilik @thm:symb-transitive teoreminden çıkar. $\Sigma_A$ kümesinin her noktasında $0$ sembolü ya bütün çift numaralı yerlerde ya da bütün tek numaralı yerlerde durur. $U = V = [0] \cap \Sigma_A$ olsun. $s \in U$ ise $n$ tek sayıyken $\sigma^n(s)$ dizisi $1$ ya da $2$ ile başlar, bu yüzden $\sigma^n(U) \cap V = \emptyset$.
4. $\Sigma_A \cap [0]$ kümesinin bir noktası $0\, a_1\, 0\, a_2\, 0 \ldots$ biçimindedir, burada $a_k \in \{ 1, 2 \}$, ve $\sigma^2$ onu $0\, a_2\, 0\, a_3 \ldots$ noktasına gönderir. $1, 2$ sembolleri $0, 1$ diye yeniden adlandırılırsa $s \mapsto a_1 a_2 \ldots$ dönüşümü, $\Sigma_2$ üzerine bir homeomorfizmadır ve $\sigma^2$ dönüşümünü $\sigma$ dönüşümüne çevirir.
:::

::: solution exr:symb-golden-entropy
1. Uzunluğu $n + 2$ olan izinli bir kelime $0$ ile ya da $01$ ile biter. Birinci durumda geri kalanı uzunluğu $n + 1$ olan herhangi bir izinli kelimedir, ikinci durumda uzunluğu $n$ olan herhangi bir izinli kelimedir. Bu yüzden $W_{n+2} = W_{n+1} + W_n$ ve $W_1 = 2 = F_3$, $W_2 = 3 = F_4$ ile $W_n = F_{n+2}$ elde ederiz.
2. Binet formülüne göre $F_{n+2} = (\varphi^{n+2} - (-1/\varphi)^{n+2})/\sqrt5$, bu yüzden $\log W_n = (n + 2) \log \varphi - \log \sqrt5 + o(1)$ ve $\frac1n \log W_n \to \log \varphi = 0.4812$.
3. Yasak kelimeler $11$ ve $101$ kelimeleridir. Uzunluğu $2$ olan izinli $00$, $01$, $10$ kelimelerini sembol olarak alın ve $abc$ izinliyse $ab \to bc$ geçişine izin verin. O zaman $00 \to 00$, $00 \to 01$, $01 \to 10$ ve $10 \to 00$ geçişleri vardır; bu da @eq:symb-matrix-b içindeki $B$ matrisidir. Yani büyüme hızı $t^3 - t^2 - 1$ polinomunun gerçek kökü olan $1.4656$'dır.
:::

::: solution exr:symb-tent-third
1. $[0, 1]$ içindeki bir nokta, ancak ve ancak $I_0 \cup I_1$ içindeyse $T_3$ altında $[0, 1]$ içinde kalır. $I_0$ üzerinde dönüşüm $x \mapsto 3x$, $I_1$ üzerinde $x \mapsto 1 - (3x - 2)$ dönüşümüdür. İkisi de $x$ sayısının üçlü basamaklarını bir yer sola kaydırır ve ikincisi ayrıca $0$ ile $2$ basamaklarını değiş tokuş eder. Bu yüzden yörünge, ancak ve ancak hiçbir üçlü basamak $1$ değilse, yani $x \in C$ ise $[0, 1]$ içinde kalır.
2. $\frac13 \in I_0$, $T_3(\frac13) = 1 \in I_1$ ve $T_3(1) = 0$ sabit noktadır: güzergâh $01\overline{0}$ dizisidir. $\frac14 \in I_0$ ve $T_3(\frac14) = \frac34$, $I_1$ içinde bir sabit noktadır: güzergâhlar $0\overline{1}$ ve $\overline{1}$ dizileridir.
3. @thm:symb-logistic ispatı $c = 3$ ile işler: ters dallar $y \mapsto y/3$ ve $y \mapsto 1 - y/3$ dönüşümleri $\frac13$ oranında büzülür, bu yüzden uzunluğu $n$ olan kelimelerin aralıklarının uzunluğu $3^{-n}$ olur. Güzergâhı $\overline{01}$ olan nokta $x \in I_0$ ve $3 - 9x = x$ koşullarını sağlar, yani $x = \frac{3}{10}$ ve yörüngesi $\{ \frac{3}{10}, \frac{9}{10} \}$ kümesidir.
:::

::: solution exr:symb-tent-markov
1. $J_1 = [0, \frac13]$, $J_2 = [\frac13, \frac12]$, $J_3 = [\frac12, \frac23]$ ve $J_4 = [\frac23, 1]$ olsun. Çadır dönüşümü her birinde monotondur ve $0, \frac13, \frac12, \frac23, 1$ noktalarını $0, \frac23, 1, \frac23, 0$ noktalarına gönderir. Bu yüzden $T(J_1) = T(J_4) = J_1 \cup J_2 \cup J_3$ ve $T(J_2) = T(J_3) = J_4$, ve
$$ M = \begin{bmatrix} 1 & 1 & 1 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 1 \\ 1 & 1 & 1 & 0 \end{bmatrix} . $$
2. $\ell = (\frac13, \frac16, \frac16, \frac13)$ ile $M \ell = (\frac23, \frac13, \frac13, \frac23) = 2 \ell$.
3. Karakteristik polinom $t^2 (t - 2)(t + 1)$ olduğundan $\operatorname{tr} M^n = 2^n + (-1)^n$ olur: $2, 4, 8$ sayılarına karşılık $1, 5, 7$. $0$ sabit noktasının tek bir kodu $\overline{1}$ vardır ve $\{ \frac25, \frac45 \}$, $\{ \frac29, \frac49, \frac89 \}$ ve $\{ \frac27, \frac47, \frac67 \}$ çevrimlerinin noktalarının birer kodu vardır, örneğin $\overline{24}$, $\overline{124}$ ve $\overline{134}$. $\frac23$ sabit noktası $J_3$ ve $J_4$ içindedir ve $M_{33} = M_{44} = 0$. Kodları $\overline{34}$ ve $\overline{43}$ dizileridir; $n$ çift sayıyken iki kez sayılır, tek sayıyken hiç sayılmaz.
:::

::: solution exr:symb-invariants
1. $\sigma^n(s) = s$ ise $\sigma^n(h(s)) = h(\sigma^n(s)) = h(s)$ ve aynısı $h^{-1}$ için de geçerlidir. Yani $h$, $\sigma^n = \mathrm{id}$ koşulunu sağlayan iki nokta kümesi arasında birebir örtendir ve @thm:symb-trace teoremi $\operatorname{tr} A^n = \operatorname{tr} A'^n$ verir.
2. Sabit nokta sayıları $2$, $1$ ve $1$, periyodu $2$ olan nokta sayıları $4$, $3$ ve $\operatorname{tr} B^2 = 1$ değerleridir. Bu yüzden üç kaydırmanın hiçbir ikisi eşlenik değildir.
3. $\operatorname{tr} (A^{\mathsf T})^n = \operatorname{tr} (A^n)^{\mathsf T} = \operatorname{tr} A^n$. İki yönlü bir $s$ dizisi, her $i$ için $A_{s_i s_{i+1}} = 1$ ise $\Sigma_A$ kümesindedir. $t = R(s)$ için bu, $(A^{\mathsf T})_{t_{i} t_{i+1}} = A_{s_{-i-1} s_{-i}} = 1$ biçiminde okunur, bu yüzden $R$, $\Sigma_A$ kümesini $\Sigma_{A^{\mathsf T}}$ üzerine gönderir ve $R^{-1} = R$. Son olarak $(R \sigma s)_i = s_{1-i} = (R s)_{i-1} = (\sigma^{-1} R s)_i$, yani $R \circ \sigma = \sigma^{-1} \circ R$.
:::

::: solution exr:symb-zeta-golden
1. $1/(1 - t - t^2) = 1 + t + 2t^2 + 3t^3 + 5t^4 + 8t^5 + 13t^6 + \cdots$. $1, 3, 4, 7, 11, 18$ izleri yörünge sayılarını verir: $O_1 = O_2 = O_3 = O_4 = 1$ ve $O_5 = O_6 = 2$. $(1 - t)^{-1} (1 - t^2)^{-1} (1 - t^3)^{-1} (1 - t^4)^{-1} (1 - t^5)^{-2} (1 - t^6)^{-2}$ çarpımının katsayıları $t^6$'ya kadar aynıdır. Örneğin $t^4$ katsayısı $4 = 1{+}1{+}1{+}1 = 1{+}1{+}2 = 2{+}2 = 1{+}3 = 4$ ile beş yoldan gelir.
2. $\frac{d}{dt} \log \zeta(t) = \frac{1 + 2t}{1 - t - t^2} = 1 + 3t + 4t^2 + 7t^3 + 11t^4 + \cdots$ ve $t^{n-1}$ katsayısı $\operatorname{tr} A^n$ değeridir.
3. Logaritmik türev $\frac{2 + 2t}{1 - 2t - t^2} = 2 + 6t + \cdots$ olduğundan $N_1 = 2$ ve $N_2 = 6$. Dönüşümün $2$ sabit noktası ve asal periyodu $2$ olan $4$ noktası vardır.
:::

::: solution exr:symb-count-compute
1. @exr:symb-not-mixing içindeki matris için $W_n = 3, 4, 6, 8, 12, 16, \ldots$ ve $N_n = 0, 4, 0, 8, 0, 16, \ldots$. $C$ için $W_n = 4, 7, 13, 24, 44, 81, 149, 274, 504, 927, 1705, 3136$ ve $N_n = 1, 3, 7, 11, 21, 39, 71, 131, 241, 443, 815, 1499$. `Search` aynı sayıları verir.
2. $W_{12}/W_{11} = 1.8393$. Burada $\det(tI - C) = t (t^3 - t^2 - t - 1)$ ve en büyük kökü $1.8393$'tür. $C$ matrisi, $00, 01, 10, 11$ kelimeleri sembol alınarak $111$ içermeyen dizileri kodlar.
3. $\det(I - tC) = 1 - t - t^2 - t^3$ ve tersinin katsayıları $1, 1, 2, 4, 7, 13, 24, 44, 81$ değerleridir; bunlar kesin aritmetikte $\exp(\sum N_n t^n/n)$ ifadesinin katsayılarıyla aynıdır.
:::

::: solution exr:symb-lean
```lean
import Mathlib.LinearAlgebra.Matrix.Trace
import Mathlib.LinearAlgebra.Matrix.Notation

def goldenMean : Matrix (Fin 2) (Fin 2) ℕ := !![1, 1; 1, 0]

theorem goldenMean_trace_pow_five : Matrix.trace (goldenMean ^ 5) = 11 := by
  rw [show (5 : ℕ) = 0 + 1 + 1 + 1 + 1 + 1 from rfl]
  simp only [pow_succ, pow_zero, one_mul]
  simp [goldenMean, Matrix.trace_fin_two]
```

İlk iki satır beşinci kuvveti matrisin beş kopyasının çarpımı olarak yazar. Sonra `simp`, `!![...]` gösterimindeki $2 \times 2$ matrisleri eleman eleman çarpar ve köşegeni `Matrix.trace_fin_two` ile toplar. Dosya Mathlib ile kontrol edildi.
:::

::: solution exr:symb-shift-proof
1. $s \in [w_0 \ldots w_{n-1}]$ ise $\sigma(s)$ dizisi $w_1 \ldots w_{n-1}$ ile başlar. Tersine, $[w_1 \ldots w_{n-1}]$ kümesinin bir $t$ noktası $\sigma(w_0 t)$ noktasıdır ve $w_0 t \in [w_0 \ldots w_{n-1}]$. $n = 1$ için her $t$ noktası $\sigma(w_0 t)$ noktasıdır. $s$ noktasının ters görüntüleri, her $j$ sembolü için bir tane olmak üzere $j s$ dizileridir.
2. @prop:symb-cylinders gereğince her açık küme silindirlerin birleşimidir ve her silindir, bir silindire ya da $\Sigma_N$ kümesine örten biçimde gönderilir; bunlar açıktır.
3. $\sigma^n(s)$ ve $\sigma^n(t)$ dizileri $0$ numaralı yerde farklıdır, bu yüzden $d(\sigma^n(s), \sigma^n(t)) \ge 1$.
4. İki yönlü kaydırma için $s \ne t$ dizileri $n \in \mathbb{Z}$ yerinde farklı olsun. O zaman $\sigma^n(s)$ ve $\sigma^n(t)$ dizileri $0$ numaralı yerde farklıdır ve uzaklıkları en az $1$'dir. Tek yönlü kaydırma için $s = \overline{0}$ ve $t = 0^m 1 \overline{0}$ alın, burada $m \ge 1$. $d(\sigma^n(s), \sigma^n(t))$ uzaklıkları $n \le m$ için $2^{n - m} \le 1$, sonrasında $0$'dır. Bu yüzden $1$'den büyük hiçbir sabit bütün çiftler için işlemez.
:::

::: solution exr:symb-edge-shift
1. Ayrıtlar semboller olur ve ancak ve ancak $e$ ayrıtı $f$ ayrıtının başladığı köşede bitiyorsa $A_{ef} = 1$ olur. Bu durumda $\Sigma_A$ kümesinin dizileri ayrıt yürüyüşleridir.
2. $\sigma^n(s) = s$ koşulunu sağlayan bir nokta, $n$ ayrıtlı kapalı bir yürüyüştür ve $(M^n)_{ii}$, paralel ayrıtlar ayrı sayılarak, $i$ köşesindeki $n$ ayrıtlı kapalı yürüyüşleri sayar. Toplam $\operatorname{tr} M^n$ değeridir.
3. Madde 2 ve @thm:symb-trace gereğince her $n$ için $\operatorname{tr} A^n = \operatorname{tr} M^n$. Bu yüzden @eq:symb-zeta-det gereğince $\det(I - tA) = 1/\zeta(t)$. @thm:symb-zeta ispatı yalnızca kuvvetlerin izlerini kullanır, bu yüzden negatif olmayan tam sayılardan oluşan $M$ matrisi için de $\det(I - tM) = 1/\zeta(t)$ verir. İkisi de formal kuvvet serisi olarak geçerlidir ve iki determinant da polinomdur.
4. $a, b$, $1$ köşesindeki iki ilmek olsun; $c$, $1 \to 2$ ayrıtı, $d$, $2 \to 1$ ayrıtı ve $e$, $2$ köşesindeki ilmek olsun. $a$, $b$ ya da $d$ ayrıtından sonra gelebilen ayrıtlar $a, b, c$ ayrıtlarıdır ve $c$ ya da $e$ ayrıtından sonra gelebilenler $d, e$ ayrıtlarıdır. Bu yüzden $A$ şudur:
$$ A = \begin{bmatrix} 1 & 1 & 1 & 0 & 0 \\ 1 & 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 1 \\ 1 & 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 1 \end{bmatrix} , $$
ve $\operatorname{tr} A^n = \operatorname{tr} M^n = \lambda^n + \lambda^{-n}$, burada $\lambda = \varphi^2$.
:::

::: solution exr:symb-transitive-proof
1. $i$-inci satırda bir $1$ vardır, yani $i$'den sonra bir $j$ gelebilir; $j$-inci satırda bir $1$ vardır, ve böyle devam eder. Bu, $i$ ile başlayan bir $\Sigma_A$ noktası verir.
2. Madde 1 gereğince $U$ ve $V$ kümeleri açık ve boş değildir. $s \in U$ ve $\sigma^n(s) \in V$ ise $s_0 s_1 \ldots s_n$ dizisi $i$'den $j$'ye bir yürüyüştür. Yani her köşeden her köşeye bir yol vardır ve $A$ indirgenemezdir.
3. Karıştırıcılığı $[i] \cap \Sigma_A$ ve $[j] \cap \Sigma_A$ kümelerine uygulayın: her $n \ge n_{ij}$ için $i$'den $j$'ye uzunluğu $n$ olan bir yürüyüş vardır, yani $(A^n)_{ij} > 0$. $m = \max_{i,j} n_{ij}$ ile $A^m > 0$.
4. $1$ sembolünden sonra hiçbir şey gelemez, bu yüzden $\Sigma_A = \{ \overline{0} \}$. Tek noktalı bir uzayın boş olmayan tek açık kümesi $\Sigma_A$ kümesidir ve kaydırma karıştırıcıdır. Matris indirgenemez değildir, çünkü $1$'den $0$'a bir yol yoktur. Madde 1 bozulur: $[1] \cap \Sigma_A$ boştur, bu yüzden madde 2, $j = 1$ için uygulanamaz.
:::

::: solution exr:symb-logistic-proof
1. $a = (1 - \sqrt{1 - 4/4.1})/2 = 0.4219$ ve $|f'(a)| = \sqrt{4.1^2 - 4 \cdot 4.1} = \sqrt{0.41} = 0.640$. Yani iç uçlar $a$ ve $1 - a$ yakınında $|f'| < 1$.
2. Uzunluğu $2$ olan her $w$ için $I_w$ aralığı $g_{w_0}(g_{w_1}([0, 1]))$ aralığıdır. $y$, $[0, 1]$ içinde eşit aralıklı olmak üzere $x = g_{w_0}(g_{w_1}(y))$ biçimindeki $20001$ noktada $|f'(x) f'(f(x))|$ değerini hesaplamak, dört aralık üzerinde minimum olarak $1.733$ verir. Izgara, $(f^2)''$ büyüklüğüne göre yeterince ince olduğundan, aralıkların tamamı üzerindeki minimum $1.7$'nin üzerinde kalır.
3. $w$'nin uzunluğu $n$ olsun ve $x, y \in I_w$ olsun. $k \le n - 2$ için $f^k(x)$ ve $f^k(y)$ noktaları $\Lambda_2$ kümesinin aynı aralığındadır, bu yüzden bu adımlar için iki yörünge boyunca $|(f^2)'| \ge 1.7$. Zincir kuralına göre $I_w$ üzerinde $|(f^{n-1})'| \ge 0.64 \cdot 1.7^{(n-2)/2}$; arta kalan tek adım için $0.64$ çarpanı gelir. Ortalama değer teoremi $C = a \cdot 1.7 / 0.64$ ile $|I_w| \le C \cdot 1.7^{-n/2}$ verir.
4. @thm:symb-logistic ispatı, @eq:symb-length yerine 3. maddedeki sınırla işler: iç içe aralıklar noktalara büzülür, $S$ bir homeomorfizmadır ve $\Lambda$ hiçbir aralık içermez.
:::

::: solution exr:symb-morse-source
1. Morse ve Hedlund yüzeyi parçalara ayırır ve bir geodeziğin sırayla kestiği parçaları ya da kenarları kaydeder. Jeodezik boyunca bir sonraki kesişime geçmek, dizinin kaydırılmasıdır.
2. Bir dizide görünen her blok sınırlı bir uzaklık içinde yeniden görünüyorsa diziye tekrarlayan dizi denir. Morse dizisi tekrarlayandır ve periyodik değildir. Yörünge kapanışı $\Sigma_2$ değildir: dizi $01$ ve $10$ bloklarından oluşur ve $000$ bloğunu içermez, bu yüzden $[000]$ açık kümesi yörünge kapanışına rastlamaz.
3. Teorem, bir $n$ için uzunluğu $n$ olan en çok $n$ farklı bloğa sahip bir dizinin bir yerden itibaren periyodik olduğunu söyler. Yani bir yerden itibaren periyodik olmayan bir dizinin her $n$ için uzunluğu $n$ olan en az $n + 1$ bloğu vardır. İndirgenemez matrisli ve $\lambda > 1$ olan sonlu tipte bir alt kaydırmanın $W_n$ sayıları $\lambda^n$ gibi büyür; bu, $n + 1$'den çok daha hızlıdır.
:::

::: solution exr:symb-bowen-source
1. Bowen ve Lanford, kaydırmanın kapalı değişmez alt kümelerdeki kısıtlamalarını ele alır ve $A$ matrisli sonlu tipte bir alt kaydırma için $\zeta = 1/\det(I - tA)$ olduğunu ispatlar.
2. Argümanları bir sayma argümanıdır. Alt kaydırmaların zeta fonksiyonlarının sayılamaz çoklukta değer aldığını, rasyonel katsayılı rasyonel fonksiyonların ise yalnızca sayılabilir çoklukta olduğunu gösterirler. Bu yüzden bazı alt kaydırmaların zeta fonksiyonları rasyonel değildir.
3. Cayley-Hamilton teoremine göre $A^N = c_1 A^{N-1} + \cdots + c_N I$, burada $\det(tI - A) = t^N - c_1 t^{N-1} - \cdots - c_N$. $A^{n-N}$ ile çarpıp iz almak, $n > N$ için $N_n = c_1 N_{n-1} + \cdots + c_N N_{n-N}$ verir. $B$ için bu, $N_n = N_{n-1} + N_{n-3}$ olur. Sonra $q(t) = 1 - c_1 t - \cdots - c_N t^N$ için $q(t) \sum_n N_n t^{n-1}$ bir polinomdur. Yani $\frac{d}{dt} \log \zeta$ rasyoneldir. $\zeta$ fonksiyonunun kendisinin rasyonel olması için daha fazlası gerekir: @thm:symb-zeta ispatındaki özdeğerler.
:::
