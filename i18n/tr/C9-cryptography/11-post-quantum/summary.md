---
title: Özet
source: content/C9-cryptography/11-post-quantum/summary.md
source_hash: "737b606f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir saldırgan şifreli metinleri şimdi kaydedip bir kuantum bilgisayarı olduğunda okuyabilir, bu yüzden önce anahtar değişimi değişmelidir. 13 Ağustos 2024 tarihli FIPS 203, 204 ve 205 standartları, her biri beş güç kategorisinin birkaçında olmak üzere, ML-KEM, ML-DSA ve SLH-DSA'yı verir.
- $n$, 2'nin bir kuvveti olmak üzere $R_q = \mathbb{Z}_q[X]/(X^n + 1)$ halkasının, başa dönüşte işaret değiştiren bir çarpımı vardır (@def:pqcs-ring, @eq:pqcs-negacyclic). Bir çarpım, bir negaçevrimsel matris çarpı bir vektördür, ama yalnızca $n$ sayı saklanır. $X^n + 1$, $\Phi_{2n}$ siklotomik polinomudur.
- Modül LWE, $R_q$ üzerindeki $b = sA + e$'yi düzgün dağılımlı bir vektörden ayırmayı ister (@def:pqcs-module-lwe). Bu, matrisinde bir örüntü olan LWE'dir ve uygun parametreler için, modül kafesleri üzerindeki problemlerin en kötü durumu kadar zordur (@prop:pqcs-module-worst-case).
- $q \equiv 1 \pmod{2n}$ ise $X^n + 1$'in köklerinde değer alma, $R_q$'dan $\mathbb{Z}_q^n$ üzerine bir izomorfizmadır (@thm:pqcs-ntt). Kelebekler onu $(n/2) \log_2 n$ çarpımla hesaplar (@alg:pqcs-ntt).
- 3329 modülünde 17'nin mertebesi 256'dır ve hiçbir elemanın mertebesi 512 değildir, bu yüzden $X^{256} + 1$, derecesi 2 olan 128 indirgenemez çarpanın çarpımıdır (@prop:pqcs-kyber-split). 8 380 417 modülünde doğrusal çarpanlara ayrılır.
- K-PKE, küçük sırlar ve yuvarlanmış şifreli metinlerle Regev'in $R_q$ üzerindeki şemasıdır (@def:pqcs-k-pke). Toplam hatanın her katsayısı $\lvert N_i \rvert \le 831$ koşulunu sağladığında şifreyi doğru çözer ve ML-KEM-768 için $2^{-164.8}$ olasılıkla başarısız olur (@prop:pqcs-correctness). Modül LWE onu seçilmiş açık metinler altında güvenli kılar (@thm:pqcs-pke-secure).
- ML-KEM, K-PKE'yi bir sonraki maddenin dönüşümünün içine koyar (@alg:pqcs-ml-kem). ML-KEM-768 için anahtar 1184 bayt, şifreli metin 1088 bayttır.
- Fujisaki ve Okamoto'nun dönüşümü rastgeleliği mesajdan türetir, kapsül açmada yeniden şifreler ve gizli bir sözde rastgele anahtarla reddeder (@def:pqcs-fo). Rastgele kâhin modelinde, seçilmiş açık metinler altındaki güvenliği, @eq:pqcs-fo-bound sınırındaki kayıpla, seçilmiş şifreli metinler altındaki güvenliğe dönüştürür (@thm:pqcs-fujisaki-okamoto).
- İkinci şifreleme olmadan, değiştirilmiş bir ElGamal şifreli metni, kapsül açmanın meydan okuma anahtarını ele vermesine yol açar (@prop:pqcs-reaction-attack).
- Küçük tam sayı katsayılı bir $y + c s$ cevabı anahtarı gösterir. İmzalayan yalnızca, her $v$ kaydırması için $S - v \subseteq Y$ olan bir $S$ kümesindeki cevapları tutarsa, anahtar ne olursa olsun tutulan cevap $S$ üzerinde düzgün dağılımlı, deneme sayısı ise geometriktir (@thm:pqcs-aborts). Bu, vazgeçmeli Fiat-Shamir'dir.
- ML-DSA, $R_q$ üzerinde bu yolla imzalar (@alg:pqcs-ml-dsa). Açık anahtar $t$'nin yalnızca $t_1$ yüksek bitlerini tutar ve ipuçları, doğrulayıcının $w$'nin yüksek bitlerini yeniden kurmasını sağlar (@prop:pqcs-rounding, @prop:pqcs-ml-dsa-correct). Bir imza, üç küme için ortalama yaklaşık 4.25, 5.1 ve 3.85 deneme alır. ML-DSA-44'ün açık anahtarı 1312 bayt, imzaları 2420 bayttır.
- SLH-DSA yalnızca bir özet fonksiyonuna dayanır. Merkle ağaçlarından bir hiperağaç, mesajın özetinin seçtiği, birkaç seferlik bir şema olan bir FORS anahtarını imzalar (@def:pqcs-hypertree, @def:pqcs-fors, @alg:pqcs-fors). Bir imza $(1 + k(1 + a) + h + d(2n + 3)) n$ bayttır; bu, 7856 ile 49 856 arasındadır (@prop:pqcs-slh-sizes).
- Aralık 2026'da X25519MLKEM768 hibrit değişimi bir yönde 1216, öbür yönde 1120 bayt gönderir. Falcon'dan gelen FN-DSA, FIPS 206 olarak geliştirilmektedir; kodlardan yapılan HQC ise Mart 2025'te seçildi.
- Rastgele bir doğrusal kodu çözmek ikinci bir zor problemdir. McEliece bir Goppa kodunu rastgele bir tabanın arkasına gizler ve şeması @def:pqcs-fo türünden bir dönüşüm gerektirir. LWE'nin bir örneği, $C_A$ kodunun, küçük bir hata eklenmiş bir kelimesidir; SIS'in bir çözümü ise dual kodun kısa bir kelimesidir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $R_q$ | $n$, 2'nin bir kuvveti ve $q \ge 2$ olmak üzere $\mathbb{Z}_q[X]/(X^n + 1)$ halkası | @sec:pqcs-module-lwe |
| $\psi$ | $\mathbb{Z}_q$'da mertebesi $2n$ olan bir eleman | @sec:pqcs-ntt |
| $\mathrm{NTT}(a)$ | $a \in R_q$'nun $\psi, \psi^3, \dots, \psi^{2n-1}$ köklerindeki değerleri | @sec:pqcs-ntt |
| $\mathrm{BitRev}_L(i)$ | $L$ ikili basamağı, $i$'ninkilerin ters sırada dizilmişi olan sayı | @sec:pqcs-ntt |
| $B_\eta$ | $\{-\eta, \dots, \eta\}$ üzerindeki merkezlenmiş binom dağılımı; düzgün dağılımlı iki bitin $\eta$ farkının toplamının dağılımı | @sec:pqcs-ml-kem |
| $\mathrm{Compress}_d(x)$ | $x \in \mathbb{Z}_q$'nun $d$ bite yuvarlanması, $\lceil 2^d x/q \rfloor \bmod 2^d$ | @sec:pqcs-ml-kem |
| $\mathrm{Decompress}_d(y)$ | $d$ bitten $\mathbb{Z}_q$'ya geri dönüşüm, $y \mapsto \lceil q y/2^d \rfloor$ | @sec:pqcs-ml-kem |
| $d_u$, $d_v$ | ML-KEM'in bir şifreli metninde $u$'nun ve $v$'nin bir katsayısının bit sayıları | @sec:pqcs-ml-kem |
| $\delta$ | bir şifreleme şemasının başarısızlık olasılığı | @sec:pqcs-fo |
| $\mathrm{FO}[\mathrm{PKE}]$ | dönüşümün $\mathrm{PKE}$'den yaptığı anahtar kapsülleme mekanizması | @sec:pqcs-fo |
| $\gamma$, $\beta$ | ML-DSA'nın reddetme adımında nonce'un sınırı ve $c s$ kaydırmasının sınırı | @sec:pqcs-ml-dsa |
| $\gamma_1$ | ML-DSA'nın $y$ nonce'unun katsayılarının sınırı | @sec:pqcs-ml-dsa |
| $\gamma_2$ | ML-DSA'nın yüksek bitlerinin adımının yarısı | @sec:pqcs-ml-dsa |
| $\mathrm{HighBits}(r)$ | ML-DSA'da, $-\gamma_2 \le r_0 \le \gamma_2$ ile $q$ modülünde $r = 2\gamma_2 r_1 + r_0$ yazılışında $r \in \mathbb{Z}_q$'nun $r_1$ yüksek kısmı | @sec:pqcs-ml-dsa |
| $\mathrm{len}$ | SLH-DSA'nın bir tek seferlik anahtarının zincir sayısı, $2n + 3$ | @sec:pqcs-slh-dsa |
| $n$, $h$, $d$, $h'$, $a$, $k$ | SLH-DSA'da bir özet değerinin bayt sayısı, hiperağacın yüksekliği, katman sayısı, bir ağacın yüksekliği, bir FORS ağacının yüksekliği ve FORS ağaçlarının sayısı | @sec:pqcs-slh-dsa |
