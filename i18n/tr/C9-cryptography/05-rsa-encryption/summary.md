---
title: Özet
source: content/C9-cryptography/05-rsa-encryption/summary.md
source_hash: "f0f24b8a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Açık anahtarlı bir şemanın şifreleme için bir $pk$ açık anahtarı, şifre çözme için bir $sk$ gizli anahtarı vardır (@def:rsac-public-key-encryption). Güvenliği, seçilmiş açık metinli ve seçilmiş şifreli metinli oyunlarla tanımlanır (@def:rsac-pke-security). Saldırganda $pk$ vardır, bu yüzden kendisi şifreleyebilir ve rastgele seçimleri olmayan bir şema başarısız olur (@prop:rsac-deterministic). Bir meydan okuma, $t$ çarpanı dışında, $t$ meydan okuma kadar iyidir (@prop:rsac-one-message).
- Bir anahtar kapsülleme mekanizması yeni bir anahtar gönderir ve simetrik bir şifre mesajı o anahtar altında taşır (@def:rsac-kem). İki yarı da CCA güvenli olduğunda ikili, @eq:rsac-hybrid-bound içindeki kayıpla, CCA güvenlidir (@thm:rsac-hybrid).
- $ed \equiv 1 \pmod{\lambda_C(N)}$ ise $x \mapsto x^e$, $\mathbb{Z}/N\mathbb{Z}$'nin, tersi $y \mapsto y^d$ olan bir permütasyonudur (@lem:rsac-carmichael). RSA varsayımı, $d$ olmadan düzgün dağılımlı tersinir bir elemanda bu permütasyonun tersini almanın zor olduğunu söyler (@def:rsac-rsa-problem). $d$'yi bulmak $N$'yi çarpanlara ayırmak kadar zordur: $e, d$ ikilisi, ortalama en çok iki @alg:rsac-factor-from-d turunda çarpanları verir (@thm:rsac-factor-from-d).
- Ders kitabı RSA'sı, yani $c = m^e \bmod N$, iki oyunda da başarısız olur: rastgele seçim yapmaz, $m$'nin Jacobi sembolünü gösterir ve biçimlendirilebilirdir (@prop:rsac-textbook-fails). $e = 3$ ile üç kullanıcıya gönderilen bir mesaj, Çin kalan teoremi ve bir küpkök ile bulunur (@prop:rsac-broadcast).
- $q < p < 2q$ ve $d < N^{1/4}/3$ ise, $ed = 1 + k\varphi(N)$ olmak üzere $k/d$, $e/N$'nin bir yakınsayanıdır (@thm:rsac-wiener); bu yüzden açık anahtar $d$'yi ve çarpanları verir (@alg:rsac-wiener). Coppersmith yöntemi bir polinomun $N$ modülündeki küçük köklerini bulur (@prop:rsac-coppersmith), bu yüzden $e = 3$ ile, biçimi bilinen ve bitlerinin üçte birinden azı bilinmeyen bir mesaj korunmaz.
- RSA mekanizması düzgün dağılımlı tersinir bir $x$'i $c = x^e \bmod N$ olarak şifreler ve $H(x)$ anahtarını alır. Rastgele bir $H$ kâhiniyle, hiçbir kayıp olmadan CCA güvenlidir: bir saldırgan, RSA problemi için en az onun avantajına sahip bir algoritma verir (@thm:rsac-rsa-kem). OAEP, bir mesajı $k_1$ sıfır ve $k_0$ rastgele bitle, $G$ ve $H$ kâhinleriyle iki turdan geçirerek doldurur (@eq:rsac-oaep). RSA-OAEP, RSA varsayımı altında rastgele kâhin modelinde, bir kare kaybeden bir sınırla CCA güvenlidir (@prop:rsac-oaep).
- PKCS #1 v1.5'in dolgusu seçilmiş şifreli metinler altında güvenli değildir. Yalnızca bir şifreli metnin doğru biçimde bir $\texttt{00 02} \ldots$ bloğu olarak çözülüp çözülmediğini söyleyen bir kâhin, @alg:rsac-bleichenbacher ile bloğun tamamını verir. Bir alıcı böyle bir cevap vermemelidir; OAEP ve @thm:rsac-rsa-kem içindeki RSA mekanizması, her sorguyu kapsayan ispatlarla kurulur.
- $N = pq$ modülünde kare alma için, düzgün dağılımlı bir karenin bir karekökü en az $\frac12$ olasılıkla bir çarpan verir (@thm:rsac-rabin). Aynı indirgeme Rabin kriptosistemini şifre çözme sorgularıyla kırar: her sorgu çarpanları en az $\frac12$ olasılıkla verir (@pit:rsac-rabin-cca).
- Goldwasser-Micali şeması bir biti $z^b x^2 \bmod N$ olarak şifreler (@def:rsac-goldwasser-micali). Karesel kalan varsayımı altında CPA güvenlidir: bir saldırgan, avantajı onunkinin yarısı olan bir ayırt edici verir (@thm:rsac-goldwasser-micali).
- Karesel elek pürüzsüz $Q(x) = x^2 - N$ değerlerini toplar ve onları 2 modülüne göre doğrusal cebirle bir $X^2 \equiv Y^2 \pmod N$ denkliğinde birleştirir (@alg:rsac-quadratic-sieve). Sezgisel süresi $L(N)^{1 + o(1)}$'dir. Sayı cismi eleği, @eq:rsac-nfs-cost içindeki $(\ln N)^{1/3} (\ln \ln N)^{2/3}$ üssüyle daha hızlıdır.
- Düzgün dağılımlı tersinir bir elemanın mertebesi, en az $\frac12$ olasılıkla $N$'nin bir çarpanını verir (@prop:rsac-order-factoring). Shor'un algoritması mertebeleri bir kuantum bilgisayarda polinom zamanda bulur, bu yüzden böyle bir bilgisayar $N$'yi çarpanlara ayırır ve RSA'yı kırardı.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$ | anahtar, şifreleme ve şifre çözme algoritmalarıyla açık anahtarlı bir şifreleme şeması | @sec:rsac-opening |
| $pk$ | açık anahtarlı bir şifreleme şemasının açık anahtarı | @sec:rsac-opening |
| $sk$ | açık anahtarlı bir şifreleme şemasının gizli anahtarı | @sec:rsac-opening |
| $\mathcal{M}_{pk}$ | $pk$ açık anahtarının belirlediği sonlu mesaj kümesi | @sec:rsac-opening |
| $(\mathrm{Gen}, \mathrm{Encaps}, \mathrm{Decaps})$ | anahtar, kapsülleme ve kapsül açma algoritmalarıyla bir anahtar kapsülleme mekanizması | @sec:rsac-hybrid |
| $\mathrm{GenRSA}$ | bir $N = pq$ modülü ile $e$ ve $d$ üslerini veren RSA anahtar üreteci | @sec:rsac-assumption |
| $G, H$ | OAEP'nin $k_0$ ve $k - k_0$ girdi bitli iki rastgele kâhini; $k_0$ rastgele bitlerin sayısıdır | @sec:rsac-padding |
| $B$ | PKCS #1 v1.5 dolgusuna saldırıda, $k$ baytlık bir modül için $256^{k-2}$ sayısı | @sec:rsac-padding |
| $J_N$ | $N$ modülünde Jacobi sembolü $1$ olan tersinir elemanların kümesi | @sec:rsac-rabin |
| $QR_N$ | $N$ modülündeki tersinir elemanlar arasındaki karelerin kümesi | @sec:rsac-rabin |
| $Q(x)$ | karesel eleğin $x$'teki $x^2 - N$ değeri | @sec:rsac-factoring |
| $L(N)$ | $N$'yi çarpanlara ayırmanın maliyetindeki $\exp(\sqrt{\ln N \, \ln \ln N})$ fonksiyonu | @sec:rsac-factoring |
