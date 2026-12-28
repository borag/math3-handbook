---
title: Kafeslerin yerine kodlar
source: content/C9-cryptography/11-post-quantum/09-pqcs-link-d5.md
source_hash: "556393ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Zor bir problem olarak kod çözme {#sec:pqcs-link-codes link=D5}

Bu kısım bölümü D5'in kodlarına bağlar ve kitabın kalanı ona bağlı değildir. NIST'in 2025'te seçtiği KEM olan HQC, hata düzelten kodlar üzerine kuruludur [@nisthqc2025]. Kodlardan açık anahtarlı şifreleme yapma fikri, bu bölümün her şemasından daha eskidir: McEliece onu 1978'de önerdi [@mceliece1978]. Burada o fikri, altındaki zor problemi ve o problemin hatalarla öğrenmeye benzerliğini veriyoruz.

$H$, $\mathbb{F}_2$ üzerinde $r \times n$ boyutlu bir matris, $e \in \mathbb{F}_2^n$ de ağırlığı $w$ olan bir vektör olsun. $s = H e^{\mathsf T}$ sütunu $e$'nin sendromudur (@def:lcod-syndrome). $H$ ve $s$'den $e$'yi bulmak, kod çözmektir: $w$ yeterince küçük olduğunda $e$ bir yan küme lideridir. D5, $H$ girdinin bir parçası olduğunda bu problemin karar biçiminin NP-zor olduğunu ifade eder (@prop:lcod-hard). Bu teoremi Berlekamp, McEliece ve van Tilborg ispatladı. Ama D5, bunun en kötü durum hakkında bir ifade olduğu ve rastgele kodlar hakkında hiçbir şey söylemediği konusunda da uyarır (@rem:lcod-hard-limits). Kriptografi daha fazlasını gerektirir: kod çözme, rastgele bir $H$ ve ağırlığı $w$ olan rastgele bir $e$ için zor olmalıdır.

En iyi genel yöntemler tahmin eder. Bilgi kümesiyle çözme (@alg:lcod-isd), hatasız $k = n - r$ konum tahmin eder. Bir tahmin, @prop:lcod-information-set-decoding gereğince en çok $\binom{n - w}{k} / \binom{n}{k}$ olasılıkla doğrudur ve bu en çok $(1 - k/n)^w$'dir. Demek ki ortalama tahmin sayısı, $R = k/n$ oranı için en az $(1 - R)^{-w}$ kadar büyür. $w$, $n$ ile orantılı büyüdüğünde maliyet $n$'ye göre üsteldir. Yöntemin daha iyi varyantları vardır, ama D5, genel kodlar için bilinen hiçbir yöntemin üstel büyümeyi ortadan kaldırmadığını belirtir. Bir kuantum bilgisayar, tahminleri @sec:pqcs-opening kısmındaki genel aramayla yürütebilir.

## McEliece'in şeması

Şema, hızlı bir çözücüsü olan bir kodu, rastgele görünen bir matrisin arkasına gizler.

1. Anahtar üretimi: uzunluğu $n$, boyutu $k$ olan, $t$ hata için hızlı bir $D$ çözücüsü bulunan bir $C$ ikili kodu ve $C$'nin bir $G$ üreteç matrisini (@def:lcod-generator) seçin. Tersinir bir $k \times k$ matris $S$ ve bir $n \times n$ permütasyon matrisi $P$ seçin. Açık anahtar $G' = S G P$ ve $t$'dir. Gizli anahtar $S$, $P$ ve çözücüdür.
2. $m \in \mathbb{F}_2^k$'nin şifrelenmesi: ağırlığı $t$ olan düzgün dağılımlı bir $e \in \mathbb{F}_2^n$ çekin ve $y = m G' + e$ gönderin.
3. Şifre çözme: $y P^{-1} = (m S) G + e P^{-1}$'i hesaplayın, onu $D$ ile $(mS) G$ kod kelimesine çözün, $mS$'yi okuyun ve $S^{-1}$ ile çarpın.

Şifre çözme doğrudur. $e P^{-1}$ kelimesi, konumları permütasyona uğramış $e$'dir, bu yüzden ağırlığı $t$'dir. Demek ki $y P^{-1}$, $C$'nin bir kod kelimesi artı $t$ hatadır ve $D$ o kod kelimesini döndürür. $G$'nin rankı $k$ olduğundan kod kelimesi $mS$'yi, sonra da $m$'yi belirler.

McEliece, D5'in @sec:rsb-subfield kısmında tanımladığı ve hızlı bir çözücüsü olan ikili Goppa kodlarını aldı [@mceliece1978]. Örneğinin uzunluğu $n = 2^{10} = 1024$'tür ve $\mathbb{F}_{2^{10}}$ üzerinde derecesi 50 olan bir Goppa polinomundan gelen $t = 50$ hatası vardır, bu yüzden boyutu yaklaşık $1024 - 50 \cdot 10 = 524$'tür [@mceliece1978]. Bu sayılara sahip rastgele bir kod için D5'in sınırı, $n = 1024$, $k = 524$ ve $w = 50$ ile @eq:lcod-isd-bound gereğince, ortalama en az $2^{53.6}$ tahmin verir. Rastgele bir ikili kare matrisin tersinir olması olasılığı olan, @ex:lcod-isd içindeki $0.2888$ çarpanıyla bu yaklaşık $2^{55.4}$ tahmindir ve her tahmin bir yok etmeye mal olur. Yöntemin daha iyi varyantları bunu aşağı çeker.

Şemanın güvenliği iki varsayıma dayanır. Birincisi, $G'$'nün rastgele bir üreteç matrisinden ayırt edilemediğidir: Goppa kodunun yapısı gizli kalmalıdır. İkincisi, rastgele bir kodu çözmenin zor olduğudur. İkisi de geçerliyse bir saldırgan rastgele bir kod ve $t$ hatalı bir kelime görür; bu da yukarıdaki problemdir.

Şema, @sec:pqcs-fo kısmının ele aldığı kusurları taşır. Seçilmiş açık metinler altında güvenli değildir. Bir $m^*$ tahmini için herkes $y + m^* G' = (m + m^*) G' + e$'yi hesaplayabilir. $m^* = m$ ise bu kelime, ağırlığı $t$ olan $e$'dir. Aksi hâlde sıfırdan farklı bir kod kelimesi artı $e$'dir. Kod $t$ hatayı düzeltir, bu yüzden sıfırdan farklı bir kod kelimesinin ağırlığı en az $2t + 1$, toplamın ağırlığı ise en az $t + 1$'dir. Şema ayrıca biçimlendirilebilirdir: herhangi bir $m'$ için $y + m' G'$ kelimesi $(m + m') G' + e$'ye eşittir, yani aynı hatalarla $m + m'$'nün bir şifreli metnidir. Bu yüzden kodlardan yapılan ve seçilmiş şifreli metinlere direnmesi gereken bir şema, @def:pqcs-fo türünden bir dönüşümün içinde, bir KEM olarak kullanılır.

Bedeli anahtarın boyutudur. Sistematik biçimdeki (@thm:lcod-systematic) bir üreteç matrisi $[\, I_k \mid A \,]$'dır ve yalnızca $A$'nın gönderilmesi gerekir. McEliece'in örneği için bu $524 \cdot 500 = 262\,000$ bit, yani 32 750 bayttır. ML-KEM-768'in kapsülleme anahtarı 1184 bayttır [@fips203]. Rastgele bir doğrusal kodun, matrisini kısaltan bir yapısı yoktur. Satırları bir satırın çevrimsel kaydırmaları olan bir matrisi o satır verir, bu yüzden böyle matrisleri olan kodların anahtarları, $R_q$ halkasının kafesler için yaptığı gibi, çok daha kısadır.

## Kod çözme olarak hatalarla öğrenme

ML-KEM ve ML-DSA'nın altındaki problem de bir kod çözme problemidir. $q$ bir asal olsun, böylece $\mathbb{Z}_q$, $\mathbb{F}_q$ cismi olur; $A \in \mathbb{F}_q^{n \times m}$'nin rankı $n$ olsun. $A$'nın satırları $C_A = \{ sA : s \in \mathbb{F}_q^n \}$ doğrusal kodunu gerer; bu, üreteç matrisi $A$ olan bir $[m, n]_q$ kodudur (@def:lcod-linear-code, @def:lcod-generator). @def:latw-lwe tanımındaki bir $b = sA + e$ örneği, $e$ hatası eklenmiş $sA$ kod kelimesidir. $s$'yi bulmak, Regev'in belirttiği gibi [@regev2009, Kısım 1], $b$'yi rastgele bir doğrusal kodda çözmektir. @eq:latw-primal içindeki $\Lambda_q(A)$ kafesi, $q$ modülüne indirgenmesi $C_A$'da olan tam sayı vektörlerinin kümesidir.

Denetimler de birbirine karşılık gelir. $H$, $C_A$'nın bir parite denetim matrisi (@def:lcod-parity-check) olsun. Her $sA$ kod kelimesi $H (sA)^{\mathsf T} = 0$ koşulunu sağlar, bu yüzden $H b^{\mathsf T} = H e^{\mathsf T}$'dir. $b$'nin sendromu (@def:lcod-syndrome), yukarıdaki kodlarda olduğu gibi, hatanın sendromudur. $C_A$'nın dual kodu $\{ x \in \mathbb{F}_q^m : A x^{\mathsf T} = 0 \}$'dır ve kelimeleri, tam sayı vektörleri olarak okunduğunda, @eq:latw-perp içindeki $\Lambda_q^{\perp}(A)$'nın vektörleridir. SIS'in bir çözümü, dual kodun kısa bir kelimesidir. $\langle b, z \rangle \equiv \langle e, z \rangle$ olduğundan @prop:latw-primal önermesinden sonraki saldırı onu $b$ üzerinde bir denetim denklemi olarak kullanır.

İki problem hatanın ölçüsünde ayrılır. Ağırlığı küçük olan bir ikili hatanın sıfırdan farklı az sayıda elemanı vardır. LWE'nin bir hatasının ise sıfırdan farklı birçok elemanı vardır ve bunların her biri bir tam sayı olarak küçüktür. Regev'in normal dağılımı için $e$'nin Hamming ağırlığı yaklaşık $m(1 - 1/(\alpha q))$'dur; yanlış bir $s'$ için ise $b - s'A$'nın ağırlığı yaklaşık $m(1 - 1/q)$'dur [@regev2009, Kısım 1]. Demek ki Hamming ağırlığında doğru kod kelimesi ötekilerden yalnızca biraz daha yakındır. Onu ayırt eden, elemanların büyüklüğüdür.

Kısa bir sayım bunu Bölüm 10'un, $\{-1, 0, 1\}$ üzerinde düzgün olan oyuncak dağılımı için gösterir. $A$ düzgün dağılımlı ve $s' \ne s$ olsun. O zaman $x = s - s' \ne 0$ ile $b - s'A = e + xA$ olur. $xA$'nın her elemanı, düzgün dağılımlı bir $a_j$ sütunu için $\langle x, a_j \rangle$'dir ve sıfırdan farklı bir doğrusal form $\mathbb{F}_q$'nun her değerini eşit sıklıkta alır. Demek ki $xA$'nın elemanları, $e$ verildiğinde de, bağımsız ve düzgün dağılımlıdır. $b - s'A$'nın her elemanı $3/q$ olasılıkla, $m$ elemanın hepsi $(3/q)^m$ olasılıkla $\{-1, 0, 1\}$ içindedir. $q^n - 1$ yanlış vektör üzerinden birleşim sınırı gereğince, bir $s' \ne s$'nin, elemanları $\{-1, 0, 1\}$ içinde olan bir hata vermesi olasılığı $q^n (3/q)^m$'den küçüktür. $m = 2n$ için bu $(9/q)^n$'dir ve $q > 9$ için küçüktür. Ama gerçek $e$ hatasının Hamming ağırlığı ortalama $2m/3$'tür.

Bilgi kümesiyle çözme ilke olarak yine işler. $e_j = 0$ olan $n$ konum tahmin eder ve $s$'yi yok etmeyle bulur. Oyuncak dağılımla her konum, bağımsız olarak, $\frac13$ olasılıkla hatasızdır, bu yüzden $n$ konumluk bir tahmin $3^{-n}$ olasılıkla doğrudur. Maliyet, kodlarda olduğu gibi, $n$'ye göre üsteldir.

$q = 2$ için iki ölçü uyuşur. $\chi$, $\varepsilon$ olasılıkla $1$, aksi hâlde $0$ versin. O zaman LWE, hatalarla parite öğrenme problemidir; bu da rastgele bir ikili doğrusal kodun rastgele hatalarla çözülmesidir [@regev2009, Kısım 1]. Zorluk sonuçları farklıdır. Kodlar için D5'te yalnızca en kötü durumda NP-zorluk vardır (@prop:lcod-hard) ve @rem:lcod-hard-limits, bunun rastgele kodlar hakkında hiçbir şey söylemediği konusunda uyarır. LWE için @thm:latw-regev-worst-case, en kötü durumdaki kafes problemlerinden rastgele örneklere bir kuantum indirgemesidir, ama yalnızca $\alpha q > 2 \sqrt n$, yani $q > 2 \sqrt n$ için. Regev, ikili durumun zorluğunu açık bir soru olarak adlandırır [@regev2009, Kısım 1].

::: check chk:pqcs-link-d5
1. $e P^{-1}$'in ağırlığı neden $e$'nin ağırlığına eşittir?
2. McEliece'in şemasında, bilinmeyen bir $m$'nin bir $y$ şifreli metni verilmiştir. Gizli anahtar olmadan $m + (1, 0, \dots, 0)$'ın bir şifreli metnini yazın.
3. @prop:lcod-hard, McEliece'in şemasının güvenli olduğunu göstermeye neden yetmez?
4. $q = 7$, $A = (1, 2, 3)$, $s = 4$ ve $e = (1, 0, -1)$ olsun. $b = sA + e$'yi hesaplayın. $H = \begin{pmatrix} 5 & 1 & 0 \\ 4 & 0 & 1 \end{pmatrix}$'in $C_A$'nın bir parite denetim matrisi olduğunu kontrol edin ve $H b^{\mathsf T}$'yi $H e^{\mathsf T}$ ile karşılaştırın.
:::
