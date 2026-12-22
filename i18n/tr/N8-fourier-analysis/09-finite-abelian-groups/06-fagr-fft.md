---
title: "Hızlı Fourier dönüşümü"
source: content/N8-fourier-analysis/09-finite-abelian-groups/06-fagr-fft.md
source_hash: "1bfa937a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\omega_N = e^{2\pi i/N}$ yazın. Bu kısım şu yalın toplamları hesaplar:
$$ A_k = \sum_{j=0}^{N-1} a_j \, \omega_N^{-jk} , \qquad k = 0, \dots, N - 1 , $$ {#eq:fagr-plain}
dolayısıyla Kısım 9.3'ün gösterimiyle $\hat a(k) = \frac1N A_k$'dir. Düşünce şudur: üslerin yarısı yinelenir. $N = 2m$ ise $\omega_N^2 = \omega_m$ ve $\omega_N^m = -1$'dir. Demek ki çift sayı olan $j$ indisleri yalnızca $\mathbb{Z}/m\mathbb{Z}$'nin dalgalarını görür; tek sayı olanlar da, bir $\omega_N^{-k}$ çarpanı dışarı alındıktan sonra, yalnızca onları görür. A2 bu adımı üniter ölçeklemeyle bir alıştırma olarak, @exr:cip-fft olarak verdi.

::: theorem thm:fagr-fft (2 tabanlı dönüşüm) {lean="none: Mathlib has no fast Fourier transform"}
$N = 2m$ olsun ve $E_k$ ile $O_k$, $(a_0, a_2, \dots, a_{N-2})$ ve $(a_1, a_3, \dots, a_{N-1})$'in $m$ uzunluğundaki yalın toplamları olsun. O zaman $0 \le k < m$ için şunlar geçerlidir:
$$ A_k = E_k + \omega_N^{-k} O_k , \qquad A_{k + m} = E_k - \omega_N^{-k} O_k . $$ {#eq:fagr-step}
$N = 2^n$ için bu adımın yinelenerek kullanılması bütün $A_k$'leri $\frac N2 \log_2 N$ karmaşık çarpma ve $N \log_2 N$ karmaşık toplama ve çıkarmayla hesaplar.
:::

::: proof
@eq:fagr-plain toplamını, $0 \le r < m$ için $j = 2r$ ve $j = 2r + 1$ terimlerine ayırın. $\omega_N^{-2rk} = \omega_m^{-rk}$ olduğundan şu geçerlidir:
$$ A_k = \sum_{r=0}^{m-1} a_{2r} \, \omega_m^{-rk} + \omega_N^{-k} \sum_{r=0}^{m-1} a_{2r+1} \, \omega_m^{-rk} . $$
$0 \le k < m$ için bu, birinci formüldür. $\omega_m^{-rm} = 1$ olduğundan $k + m$'de iki toplamın değerleri aynıdır, çarpan ise $\omega_N^{-k-m} = -\omega_N^{-k}$'dir. Bu, ikinci formüldür.

$M(N)$, $N = 2^n$ için çarpmaların sayısı olsun. $N = 1$ için $A_0 = a_0$ ve $M(1) = 0$'dır. Bir adım $m$ uzunluğunda iki dönüşüm ve $m$ tane $\omega_N^{-k} O_k$ çarpımı kullanır, dolayısıyla $M(2m) = 2M(m) + m$ olur. $M(m) = \frac m2 \log_2 m$ ise $M(2m) = m \log_2 m + m = m \log_2(2m)$ olur ve formül $n$ üzerinden tümevarımla çıkar. Adım ayrıca $2m$ toplama ve çıkarma kullanır ve aynı tümevarım bunların sayısını $N \log_2 N$ olarak verir.
:::

Yönteme, $2$'nin kuvvetleri için **Cooley-Tukey algoritması** (Cooley-Tukey algorithm) denir. @eq:fagr-step içindeki her çift için bir çarpma sayarız; çarpan $1$ ya da $-i$ olup çarpma gerekmediğinde de böyle yaparız. Bu kuralla $N = 8$ için $12$, $N = 1024$ için $5120$ çarpma gerekir, oysa doğrudan toplam $1024^2 = 1\,048\,576$ çarpma yapar; bu, yaklaşık $205$ katıdır. $N = 2^{20}$ için oran yaklaşık $10^5$'tir (@fig:fagr-count).

::: figure fig:fagr-count {fig=n8-fagr-count width=0.85}
Logaritmik ölçekte, $N = 2^n$ nokta için karmaşık çarpmaların sayısı. Dolu noktalar: doğrudan toplam. İçi boş noktalar: 2 tabanlı dönüşüm. Kesikli doğru parçası $N = 1024$'tedir.
:::

::: algorithm alg:fagr-fft (2 tabanlı dönüşüm)
Özyinelemeyle:

1. girdi: $N = 2^n$ olmak üzere $a_0, \dots, a_{N-1}$. $N = 1$ ise $a_0$'ı döndürün.
2. İndisi çift sayı olan ve indisi tek sayı olan sayıların $E$ ve $O$ dönüşümlerini bu algoritmayla hesaplayın.
3. $0 \le k < \frac N2$ için $t = \omega_N^{-k} O_k$'yi hesaplayın ve $A_k = E_k + t$ ile $A_{k + N/2} = E_k - t$ alın.
4. çıktı: $A_0, \dots, A_{N-1}$.

Yerinde:

1. girdi: uzunluğu $N = 2^n$ olan bir $a$ dizisi. $j < r(j)$ olan bütün $j$'ler için $a_j$ ile $a_{r(j)}$'nin yerlerini değiştirin; burada $r(j)$, $j$'nin $n$ ikili basamağını ters sırada içerir.
2. $m = 1, 2, 4, \dots, \frac N2$ için $a$'yı $2m$ uzunluğunda bloklara ayırın. Her blokta, $0 \le k < m$ için, $u$ ve $v$, $k$ ve $k + m$ yerlerindeki elemanlar, $t = \omega_{2m}^{-k} v$ olsun ve $u, v$'nin yerine $u + t, u - t$ koyun.
3. çıktı: artık $A_0, \dots, A_{N-1}$'i içeren $a$ dizisi.
:::

```go file=examples/N8/fft/fft.go region=recursion
if N == 1 {
    return []complex128{a[0]}, 0
}
m := N / 2
even, odd := make([]complex128, m), make([]complex128, m)
for j := range m {
    even[j], odd[j] = a[2*j], a[2*j+1]
}
E, c1 := FFT(even)
O, c2 := FFT(odd)
A := make([]complex128, N)
for k := range m {
    t := root(k, N) * O[k]
    A[k], A[k+m] = E[k]+t, E[k]-t
}
return A, c1 + c2 + m
```

Özyineleme indisleri önce son ikili basamaklarına göre, sonra her yarıyı ondan önceki basamağa göre ayırır ve böyle sürer. En altta, basamakları $j_{n-1} \dots j_1 j_0$ olan indis $j_0 j_1 \dots j_{n-1}$ yerinde durur. Bu, 1. adımdaki yer değiştirmedir. Ondan sonra komşu çiftler, @fig:fagr-butterfly içindeki gibi, ilk birleştirilecek $1$ uzunluğundaki dönüşümlerdir.

```go file=examples/N8/fft/fft.go region=inplace
for j := range N {
    r := int(bits.Reverse64(uint64(j)) >> (64 - n))
    if j < r {
        a[j], a[r] = a[r], a[j]
    }
}
for m := 1; m < N; m *= 2 {
    for s := 0; s < N; s += 2 * m {
        for k := range m {
            t := w[k*(N/(2*m))] * a[s+m+k]
            a[s+k], a[s+m+k] = a[s+k]+t, a[s+k]-t
            count++
        }
    }
}
return count
```

::: figure fig:fagr-butterfly {fig=n8-fagr-butterfly width=0.95}
Soldan sağa, $m = 1, 2, 4$ ile üç geçişte, $8$ nokta üzerinde yerinde dönüşüm. Her çaprazlama iki teli $(u, v) \mapsto (u + t, u - t)$ ile birleştirir; burada $t$, $v$ ile alttaki telde yazılı çarpanın çarpımıdır. $12$ çaprazlama vardır. Kalın olan $A_1$ ve $A_5$'i hesaplar.
:::

::: example ex:fagr-fft-four (Elle dört nokta)
$a = (1, 2, 3, 4)$ için indisleri çift sayı olan $(1, 3)$ kısmı $E = (4, -2)$, indisleri tek sayı olan $(2, 4)$ kısmı $O = (6, -2)$ verir. $\omega_4^{-1} = -i$ ile adım $A_0 = 4 + 6 = 10$, $A_2 = 4 - 6 = -2$, $A_1 = -2 + (-i)(-2) = -2 + 2i$ ve $A_3 = -2 - 2i$ verir. $\sqrt 4$'e bölünce bu, Kısım 9.1'deki $X$ vektörüdür.
:::

Ters dönüşüm yeni bir program gerektirmez. @eq:fagr-inversion gereğince $a_j = \frac1N \sum_k A_k \omega_N^{jk}$'dir. Bu toplamın eşleniği, $\overline{A_k}$ sayılarının yalın dönüşümüdür. Demek ki $A_k$'lerin eşleniğini alın, dönüştürün, yeniden eşlenik alın ve $N$'ye bölün.

## Başka uzunluklar

Aynı ayırma, herhangi bir $p \ge 2$ ile $N = pm$ için işler. $0 \le s < p$ olmak üzere $j = pr + s$ yazın. O zaman
$$ A_k = \sum_{s=0}^{p-1} \omega_N^{-sk} \sum_{r=0}^{m-1} a_{pr+s} \, \omega_m^{-rk} , $$ {#eq:fagr-general-step}
olur ve içteki toplamlar $m$ uzunluğunda $p$ dönüşümdür. $\omega_N^{-sk}$ çarpanları iki toplam katmanının arasında durur. Uzunluk, aralarında asal iki sayının çarpımı olduğunda bunlardan kaçınılabilir.

$\gcd(p, q) = 1$ olmak üzere $N = pq$ olsun. $p$ modülünde $u$ ve $q$ modülünde $v$ için $N$ modülünde $j = qu + pv$ olsun. Farklı çiftler farklı $j$'ler verir: $j$'nin $p$ modülündeki sınıfı $qu$'dur ve $q$'nun $p$ modülünde bir tersi vardır, dolayısıyla $j$, $u$'yu ve aynı yolla $v$'yi belirler. Demek ki $N$ sınıfın hepsi birer kez ortaya çıkar. $\frac{jk}{N} = \frac{uk}{p} + \frac{vk}{q}$ olduğundan şu geçerlidir:
$$ A_k = \sum_{u=0}^{p-1} \omega_p^{-uk} \sum_{v=0}^{q-1} a_{qu+pv} \, \omega_q^{-vk} . $$ {#eq:fagr-coprime-step}
İçteki toplam yalnızca $u$'ya ve $q$ modülünde $k$'ye bağlıdır; dıştaki ise $p$ modülünde $k$'yi kullanır. Demek ki $q$ uzunluğunda $p$ dönüşüm, sonra $p$ uzunluğunda $q$ dönüşüm, $(k \bmod p, k \bmod q)$ çiftleriyle indislenen bir dizi verir. Çin kalan teoremi (@thm:chinese-remainder) gereğince her çift, $N$ modülünde tek bir $k$'ye aittir. Kısım 9.2'nin diliyle $\mathbb{Z}/pq\mathbb{Z}$, $\mathbb{Z}/p\mathbb{Z} \times \mathbb{Z}/q\mathbb{Z}$'ye izomorftur ve @eq:fagr-coprime-step, çarpım üzerindeki dönüşümdür. İçeride doğrudan toplamlarla bu $pq^2 + qp^2 = N(p + q)$ çarpma gerektirir; $N = 15$ için bu, $225$ yerine $120$'dir.

Algoritmalar üzerine olan D12 cildi 2 tabanlı dönüşümü böl ve yönet yönteminin bir örneği olarak inceler.

::: check chk:fagr-fft
1. $N = 16$ için 2 tabanlı dönüşüm kaç çarpma yapar?
2. $N = 8$ için, yerinde biçimin 1. adımından sonra $a_3$ nerede durur?
3. @eq:fagr-coprime-step neden $\gcd(p, q) = 1$ gerektirir?
:::
