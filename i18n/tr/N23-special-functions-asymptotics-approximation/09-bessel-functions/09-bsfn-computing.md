---
title: Hesaplama
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/09-bsfn-computing.md
source_hash: "f04ab5d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N4, $J_n(x)$'i küçük $x$ için seriyle, bütün öteki $x$'ler için aşağı doğru indirgeme bağıntısıyla hesaplar ve yukarı doğru indirgemeye karşı uyarır (@alg:frob-bessel, @pit:frob-forward-recurrence). Hankel açılımıyla üçüncü bir yöntemimiz var. Bu kısımda, hesap başlamadan önce yöntemler arasında seçim yapan bir kural, aşağı doğru yolun işe yaradığının bir ispatı ve tam duyarlıkla sıfırlar vardır. Sayılar `examples/N23/bessel` Go paketinden gelir.

## Bir fonksiyon için üç yöntem

Hedef, bir işlemin bağıl hatasının $2^{-53} \approx 1.1 \cdot 10^{-16}$ olduğu 53 ikili basamaklı aritmetikte yaklaşık $10^{-14}$'lük bir mutlak hata olsun. Seri ve Hankel açılımı için terimleri biliyoruz, dolayısıyla ne olacağını önceden söyleyebiliriz:

1. *Seri.* $2^{-53}$ çarpı en büyük terimi en çok $10^{-14}$ ise iyidir. Bu, o terimin yuvarlama hatasıdır. Dışarıda bıraktığımız parça bir sorun değildir, çünkü seri yakınsar.
2. *Hankel açılımı.* @prop:bsfn-hankel-bound gereğince, $\ell \ge n - \frac12$ ve $\ell \ge 1$ ise $\ell$ terimden sonraki hata en çok $\sqrt{2/(\pi x)} \, |a_\ell(n)| \, x^{-\ell}$'dir. Bir $\ell$ için bu en çok $10^{-14}$ ise ve $2^{-53}$ çarpı ondan önceki her terim de en çok $10^{-14}$ ise açılım iyidir.
3. *Aşağı doğru indirgeme.* İkisi de iyi değilse bunu kullanırız.

Kuralın seçimi @fig:bsfn-regions içindedir.

::: figure fig:bsfn-regions {fig=n23-bsfn-regions width=0.85}
$10^{-14}$ hedefiyle $J_n(x)$ için üç yöntem, $0 \le n \le 40$ ve $0 < x \le 60$ için metindeki kuralla hesaplanmış olarak. Kesikli $n = x$ doğrusunun altında, $J_0(x)$ ve $J_1(x)$ biliniyorsa yukarı doğru indirgeme de iş görürdü.
:::

$n = 0$ için seri $x = 7.69$'a kadar, Hankel açılımı $x = 14.39$'dan başlayarak iyidir. Büyük $n$ için ikinci sayı yaklaşık $n^2$ gibi büyür, çünkü $k < n$ olan terimler önce büyür, sonra birbirini götürür. Programda Hankel açılımının testi toplamla birlikte yürür. Burada `a` $a_k(\nu) x^{-k}$, `c` $\sqrt{2/(\pi x)}$ ve `h` $H_\nu^{(1)}$ için toplamdır.

```go file=examples/N23/bessel/bessel.go region=hankel
a, h, big := 1.0, complex(1, 0), 1.0
ik := complex(0, 1)
for k := 1.0; ; k++ {
    a *= (4*nu*nu - (2*k-1)*(2*k-1)) / (8 * k * x) // a_k(nu) / x^k
    if k >= math.Abs(nu)-0.5 && c*math.Abs(a) <= Tol {
        break // the bound holds and is small enough
    }
    if c*big*unit > Tol || k > 2*x+math.Abs(nu) {
        return 0, 0, false
    }
    h += ik * complex(a, 0)
    ik *= complex(0, 1)
    big = math.Max(big, math.Abs(a))
}
```

Kural bir yuvarlamayı sayar, bir toplamda ise birçok yuvarlama vardır. Bu yüzden programı $0 \le n \le 40$ ve $0 < x < 60$ olan $6642$ noktada Go'nun standart kütüphanesindeki Bessel fonksiyonlarıyla karşılaştırdık. En büyük fark $3.6 \cdot 10^{-14}$'tü. $n$ ve $x$'in ikisi de büyükse üç yöntemden hiçbiri hızlı değildir. Orada büyük $n$ için düzgün geçerli olan açılımlar kullanılır ve @sec:sdpt-examples bunların en basit durumunu gösterir. Genel biçim [@olver2026, Kısım 10.20] içindedir.

## Aşağı doğru yol neden işe yarar?

$x > 0$ sabit olsun. Yöntem bir $N$ mertebesinde $f_{N+1} = 0$ ve $f_N = 1$ ile başlar, $f_0$'a kadar aşağı doğru $f_{k-1} = \frac{2k}{x} f_k - f_{k+1}$ eşitliğini kullanır ve şunu döndürür:
$$ \frac{f_n}{S_N} , \qquad S_N = f_0 + 2 f_2 + 2 f_4 + \cdots \quad (\text{bütün mertebeler, en çok } N) . $$
Adı *Miller algoritması*dır [@olver2026, Kısım 3.6]. $J_{N+1}(x)$ 0 olmadığından başlangıç yanlıştır. Kesin aritmetikte, $N \to \infty$ iken $f_n/S_N \to J_n(x)$ olduğunu ispatlarız.

$J_k = J_k(x)$ ve $Y_k = Y_k(x)$ dizilerinin ikisi de indirgeme bağıntısını sağlar (@eq:bsfn-three-term, @rem:bsfn-second). @eq:bsfn-second-wronskian ve @eq:bsfn-derivative gereğince
$$ J_{k+1} Y_k - J_k Y_{k+1} = \frac{2}{\pi x} . $$ {#eq:bsfn-step-wronskian}
Büyük $k$ için serinin ilk terimi baskındır, dolayısıyla $J_k > 0$ ve $J_k \to 0$'dır. $J_k J_{k+1}$'e böleriz. $r_k = Y_k/J_k$ oranları $r_{k+1} = r_k - \frac{2}{\pi x J_k J_{k+1}}$ eşitliğini sağlar, dolayısıyla bir mertebeden başlayarak $-\infty$'a azalırlar. Bu yüzden $f_{N+1} = 0$ olan çözüm şudur:
$$ f_k = c_N \Big( J_k - \frac{Y_k}{r_{N+1}} \Big) , \qquad c_N \ne 0 . $$ {#eq:bsfn-miller}
Sabit $k$ için ikinci terim 0'a yakınsar. $r_K < 0$ olan, $k \ge K$ için $J_k > 0$ olan ve $K$'den başlayarak $r_k$'nin azaldığı bir $K$ alın. $K \le k \le N$ için $|r_k| \le |r_{N+1}|$'dir, dolayısıyla ikinci terimin modülü en çok $J_k$'dir. $\sum_k |J_k|$ toplamı sonludur. Demek ki $S_N/c_N$ toplamında limiti terim terim alabiliriz ve
$$ \frac{S_N}{c_N} \to J_0 + 2 J_2 + 2 J_4 + \cdots = 1 . $$
Son eşitlik $t = 1$ ile @eq:bsfn-generating formülüdür. Bu, iddiayı ispatlar. Yanlış başlangıçtan gelen hata, $S_N/c_N$ çarpanı dışında, $r_n/r_{N+1}$ bağıl hatasıdır ve $N$ ile son derece hızlı azalır.

İspatladığımız budur. Yoldaki yuvarlama hataları için yalnızca gördüğümüzü bildiriyoruz. İyi sonuçların nedeni aynıdır: $k$ mertebesindeki bir hata iki çözümün yeni bir karışımını başlatır ve onun $Y_k$ boyunca olan parçası aşağı inerken söner.

::: example ex:bsfn-ten (İki yönde on adım)
Kesin değer $J_{10}(1) = 2.6306151236875 \cdot 10^{-10}$'dur. $N$ mertebesinden aşağı doğru program, 53 ikili basamaklı aritmetikte şunları verir:

| $N$ | $f_{10}/S_N$ | bağıl hata | $r_{10}/r_{N+1}$ |
| --- | --- | --- | --- |
| 10 | $2.6246083461 \cdot 10^{-10}$ | $2.3 \cdot 10^{-3}$ | $2.3 \cdot 10^{-3}$ |
| 12 | $2.6306151053 \cdot 10^{-10}$ | $7.0 \cdot 10^{-9}$ | $7.0 \cdot 10^{-9}$ |
| 14 | $2.6306151236874 \cdot 10^{-10}$ | $1.2 \cdot 10^{-14}$ | $1.1 \cdot 10^{-14}$ |
| 16 | $2.6306151236875 \cdot 10^{-10}$ | $9 \cdot 10^{-17}$ | $1.1 \cdot 10^{-20}$ |

$J_0(1)$ ve $J_1(1)$'den yukarı doğru $1.2 \cdot 10^{-9}$ elde ettik. N4 aynı aritmetikte $-6.9 \cdot 10^{-9}$ elde etti. İki başlangıç yalnızca $J_1(1)$'in son ikili basamağında farklıdır.
:::

::: pitfall pit:bsfn-upward (Yukarı doğru kayıp önceden bilinir)
Yukarı doğru indirgeme, her adım kesin olsa bile başlangıcın yuvarlanması yüzünden başarısız olur. $J_1(x)$'in hatası $\varepsilon$ olsun ve geri kalan her şey kesin olsun. $e_n$ hatası, $e_0 = 0$ ve $e_1 = \varepsilon$ ile indirgeme bağıntısını sağlar, dolayısıyla @eq:bsfn-step-wronskian gereğince
$$ e_n = - \frac{\pi x}{2} \big( J_0(x) Y_n(x) - Y_0(x) J_n(x) \big) \, \varepsilon . $$
$x = 1$ için çarpan $n = 2$'de $2$, $n = 6$'da $3090$ ve $n = 10$'da $1.46 \cdot 10^8$'dir. $\varepsilon = 5 \cdot 10^{-17}$'lik bir yuvarlama hatası $7 \cdot 10^{-9}$ verir ve bu, $J_{10}(1)$'in 28 katıdır. Daha dikkatli adımlar yardımcı olmaz. $n \le x$ için çarpan zararsızdır: $0 \le n \le x \le 60$ olan bütün tam sayılar için en çok $2.2$'dir. Demek ki yönü seçmeden önce $n$ ve $x$'e bakın.
:::

$Y_n$ için yukarı doğru yol iyidir, çünkü $Y_n$ büyüyen çözümdür. Aynı kural modifiye fonksiyonlar için de geçerlidir: $K_n$ için yukarı, $I_n$ için aşağı gidin. $\nu > -1$ olan $I_\nu$ için seri her zaman iyidir, çünkü bütün terimleri pozitiftir. $K_\nu$ için program @eq:bsfn-macdonald içinde yamuk kuralını kullanır. Bu burada mükemmel bir yöntemdir, çünkü integrand $e^{-x \cosh t}$ gibi azalır.

## Sıfırlar

$J_\nu$'nün bir sıfırı için Newton yöntemi (@alg:newton) yeni bir fonksiyon gerektirmez, çünkü $J_\nu' = \frac\nu x J_\nu - J_{\nu+1}$'dir. $J_\nu$'nün bir $j$ sıfırında Bessel denklemi $J_\nu''(j) = -J_\nu'(j)/j$ verir. Demek ki küçük bir $e$ hatasıyla başlandığında sonraki hata yaklaşık $-\frac{e^2}{2j}$'dir. McMahon açılımının (@thm:bsfn-mcmahon) iki terimi iyi bir başlangıçtır:

| sıfır | başlangıç | adım 1 | adım 2 | adım 3 |
| --- | --- | --- | --- | --- |
| $j_{0,1} = 2.4048255576958$ | $4.4 \cdot 10^{-3}$ | $-4.1 \cdot 10^{-6}$ | $-3.5 \cdot 10^{-12}$ | $10^{-20}$'nin altında |
| $j_{2,1} = 5.1356223018407$ | $2.1 \cdot 10^{-2}$ | $-4.6 \cdot 10^{-5}$ | $-2.1 \cdot 10^{-10}$ | $10^{-20}$'nin altında |
| $j_{5,1} = 8.7714838159600$ | $0.23$ | $-5.7 \cdot 10^{-3}$ | $-1.8 \cdot 10^{-6}$ | $-1.8 \cdot 10^{-13}$ |

Sütunlar yaklaşım eksi sıfırı gösterir. McMahon teoremi sabit $\nu$ ve $k \to \infty$ içindir, dolayısıyla $k = 1$ için hiçbir şey vaat etmez. $\nu = -0.9, -0.8, \dots, 15$ mertebelerini ve $k = 1, \dots, 40$'ı test ettik. Bütün durumlarda yöntem doğru numaralı sıfırı en çok 6 adımda buldu. $\nu = 20$ ve $k = 1$ için bulmaz: $j_{20,1} = 25.417$ yerine $j_{20,5} = 41.413$'e gider. Daha büyük mertebeler için @prop:bsfn-interlacing önermesindeki iç içe geçme güvenli bir yol verir. $j_{\nu-1,k}$'den $j_{\nu-1,k+1}$'e olan aralıkta $J_\nu$'nün bir sıfırı vardır ve bu $j_{\nu,k}$'dir. Demek ki küçük bir mertebeden 1'lik adımlarla yukarı çıkarız ve her aralıkta Newton yöntemi, güvence olarak ikiye bölme yöntemiyle birlikte çalışır.

## Sıfırlar üzerine soruların durumu

Bu, 27 Aralık 2026'daki durumdur. Sıfırlar üzerine ünlü bir soru, disk için Pólya sanısıdır. Sanı, her $\lambda > 0$ için, $n \in \mathbb{Z}$ ve $k \ge 1$ olan $j_{|n|,k}$ sayılarından en çok $\frac{\lambda^2}{4}$ tanesinin en çok $\lambda$ olduğunu söyler. $\frac{\lambda^2}{4}$ sayısı, büyük $\lambda$ için bu sayımın baş terimidir. Filonov, Levitin, Polterovich ve Sher sanıyı, her boyuttaki yuvarlar için de ispatladı [@filonovlevitinpolterovichsher2023]. Son üç aydan, hakem değerlendirmesinden geçmemiş iki ön baskı sıfırlarla ilgilidir. Birincisi Árpád Baricz ve Dhivya Prabhu K'ye aittir ([arXiv:2610.09779](https://arxiv.org/abs/2610.09779), 7 Ekim 2026 sürümü). Her $t > 0$ için $\sum_k j_{\nu,k}^2 e^{-t j_{\nu,k}^2}$ toplamının $\nu$'ye göre monoton olduğunu söylerler. Bundan Ismail ve Miller'ın, $I_\nu$ fonksiyonlarının oranları üzerine 1982 tarihli bir sanısını elde ederler. İkincisi Speciel'e aittir ([arXiv:2612.31902](https://arxiv.org/abs/2612.31902), 16 Aralık 2026 sürümü). Disk için Pólya sanısının kısa bir ispatını ve aynı düşünceden Rayleigh formülünün (@cor:bsfn-rayleigh) bir ispatını duyurur. Bu ispatları kontrol etmedik.

::: check chk:bsfn-computing
1. Kural $J_0(50)$ için, $J_{40}(10)$ için ve $J_{30}(35)$ için hangi yöntemi seçer? @fig:bsfn-regions resmini kullanın.
2. $J_0(30), J_1(30), \dots, J_{20}(30)$ gerekiyor. İndirgeme bağıntısını hangi yönde kullanabilirsiniz?
3. $n \in \mathbb{Z}$ olan $j_{|n|,k}$ sayılarından kaçı en çok 4'tür ve Pólya'nın sınırı ne söyler?
:::
