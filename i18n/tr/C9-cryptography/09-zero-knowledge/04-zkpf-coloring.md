---
title: Verimli kontrolü olan her önerme
source: content/C9-cryptography/09-zero-knowledge/04-zkpf-coloring.md
source_hash: "ab9a6ab0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çizge izomorfizmasının özel bir biçimi vardır: $G_0$'ın rastgele bir kopyası, tanık ne olursa olsun aynı görünür. Bir çizgenin 3 renkle boyamasının böyle bir kopyası yoktur. Yine de Kısım 9.3'ün kutularıyla ispatlayıcı, her seferinde bir kenar olmak üzere bir boyama bildiğini gösterebilir ve doğrulayıcı bu olgudan başka hiçbir şey öğrenmez.

## 3 renkle boyama için ispat

Bir $(V, E)$ çizgesinin [[coloring|3 renkle boyaması]], her $uv$ kenarı için $\chi(u) \ne \chi(v)$ olan bir $\chi : V \to \{1, 2, 3\}$ dönüşümüdür (@def:coloring). Ortak girdi çizge, tanık ise 3 renkle bir boyamadır. Kutular, $\mathrm{Gen}(1^{\lvert x \rvert})$ algoritmasından gelen ve mertebesi bir $q$ asalı olan bir gruptaki şu taahhüttür:
$$ \mathrm{Com}_h(m; r) = (g^r, g^m h^r) $$ {#eq:zkpf-elgamal-commitment}
burada $x$ çizgedir. Anahtar, $g$ ve düzgün dağılımlı bir $h$ elemanıyla birlikte gruptur. Bir $(A, B)$ kutusu $A = g^r$ aracılığıyla $r$'yi, ardından $g^m = B h^{-r}$'yi belirler, bu yüzden her $h$ için mükemmel bağlayıcıdır. Karar Diffie-Hellman problemi zorsa gizler (@def:dlgc-ddh), çünkü o zaman $h^r$ düzgün dağılımlı bir eleman gibi görünür. İki olgu da @exr:zkpf-elgamal-commitment alıştırmasıdır.

Kutular her anahtar için bağlayıcıdır, bu yüzden ispatlayıcı anahtarı $\mathrm{Setup}(1^{\lvert x \rvert})$ ile kendisi çekebilir ve kutularla birlikte gönderebilir. Doğrulayıcı yalnızca $\mathrm{Setup}$ algoritmasının bu anahtarı döndürebileceğini kontrol eder. Anahtar doğrulayıcıdan gelmemelidir, çünkü $\log_g h$ değerini bilen biri her kutuyu açabilir. İspatlayıcı her turda yeni bir anahtar çeker, böylece her tur aynı protokolün bir çalıştırmasıdır.

::: algorithm alg:zkpf-coloring (3 renkle boyama ispatının bir turu)
1. girdi: bir $(V, E)$ çizgesi ve ispatlayıcı için 3 renkle bir $\chi$ boyaması
2. $\mathcal{P}$: $\{1, 2, 3\}$ kümesinin düzgün dağılımlı bir $\tau$ permütasyonunu çekin ve her $v$ köşesi için $m_v := \tau(\chi(v))$ alın
3. $\mathcal{P}$: $\mathrm{Setup}(1^{\lvert x \rvert})$ ile yeni bir $pk$ anahtarı, her $v$ köşesi için düzgün dağılımlı bir $r_v$ çekin ve $pk$ ile $c_v := \mathrm{Com}_{pk}(m_v; r_v)$ kutularını gönderin
4. $\mathcal{V}$: düzgün dağılımlı bir $uv \in E$ kenarı gönderin; kenar olmayan bir cevap ilk kenar olarak okunur
5. $\mathcal{P}$: $(m_u, r_u)$ ve $(m_v, r_v)$ açılışlarını gönderin
6. $\mathcal{V}$: $\mathrm{Setup}$ algoritması $pk$'yi döndürebiliyorsa, iki açılış da doğruysa, $m_u, m_v \in \{1, 2, 3\}$ ve $m_u \ne m_v$ ise kabul edin
:::

Açılan ikiliyi anlamdan yoksun bırakan, adım 2'deki yeniden adlandırmadır: her kenar için $(\tau(\chi(u)), \tau(\chi(v)))$, $\chi$ ne olursa olsun, birbirinden farklı iki rengin düzgün dağılımlı bir ikilisidir. O olmasaydı birçok turda birçok kenar soran bir doğrulayıcı aynı renk adlarını yeniden görür ve boyamayı bir araya getirebilirdi. Kod, ispatlayıcının çektiği bir $h$ anahtarı için, kutulardan bir kenara giden bir kural olarak verilen doğrulayıcıyla bir tur çalıştırır. Bu kural anahtarı kullanmaz.

```go file=examples/C9/zkproofs/coloring.go region=coloring
// ColorRound runs one round of the proof that col is a 3-coloring. The
// prover has drawn the key h for this round. It renames the colors by a
// random permutation and puts the color of each vertex in a box. The
// verifier asks for an edge; the prover opens the two boxes at its ends, and
// the verifier checks the openings and that the two colors are different
// colors of {1, 2, 3}.
func ColorRound(h int64, edges [][2]int, col []int64, ask func([]Box) int, r *rand.Rand) bool {
    rename := r.Perm(3)
    m := make([]int64, len(col))
    rs := make([]int64, len(col))
    boxes := make([]Box, len(col))
    for v := range col {
        m[v] = int64(rename[col[v]-1]) + 1
        rs[v] = r.Int64N(Q)
        boxes[v] = Commit(h, m[v], rs[v])
    }
    e := edges[ask(boxes)]
    u, v := e[0], e[1]
    return boxes[u].Opens(h, m[u], rs[u]) && boxes[v].Opens(h, m[v], rs[v]) &&
        m[u] != m[v] && m[u] >= 1 && m[u] <= 3 && m[v] >= 1 && m[v] <= 3
}
```

::: theorem thm:zkpf-coloring (3 renkle boyama ispatı sıfır bilgilidir)
Kutular mükemmel bağlayıcı olsun, $\mathrm{Setup}$ algoritmasının bir anahtarı döndürüp döndüremeyeceğini verimli bir algoritma kontrol edebilsin ve kutular, tavsiyeli saldırganlara karşı da, hesaplamalı olarak gizleyici olsun. Doğrulayıcı grubu kontrol edebiliyorsa ve karar Diffie-Hellman varsayımı tavsiyeli saldırganlara karşı sağlanıyorsa @eq:zkpf-elgamal-commitment kutuları bunu yapar. O zaman @alg:zkpf-coloring, 3 renkle boyanabilen çizgeler kümesi için sağlamlık hatası $1 - 1/\lvert E \rvert$ olan bir etkileşimli ispattır ve hesaplamalı sıfır bilgilidir.
:::

::: proof
Tamlık. Dürüst kutular açılır ve her kenarda $\tau(\chi(u)) \ne \tau(\chi(v))$ olur, çünkü $\chi$ bir boyamadır ve $\tau$ birebirdir.

Sağlamlık. Çizgenin 3 renkle bir boyaması olmasın ve hileci bir ispatlayıcının gönderdiği $pk$ anahtarını ve $c_v$ kutularını sabit tutun. $\mathrm{Setup}$ algoritması $pk$'yi döndüremiyorsa doğrulayıcı reddeder. Aksi hâlde kutular mükemmel bağlayıcıdır, bu yüzden her kutuyu açan en çok bir mesaj vardır. Bu mesaj varsa ve $\{1, 2, 3\}$ içindeyse $\chi'(v)$ bu mesaj, aksi hâlde $\chi'(v) = 1$ olsun. O zaman $\chi'$, 3 renkle bir boyama değildir, bu yüzden bir $uv$ kenarında $\chi'(u) = \chi'(v)$ olur. Bu kenar için ispatlayıcının her cevabı başarısız olur: ya iki kutudan birinin $\{1, 2, 3\}$ içinde bir açılışı yoktur ya da ikisi de açılır, ama yalnızca aynı renge. Doğrulayıcı bu kenarı en az $1/\lvert E \rvert$ olasılıkla sorar.

Sıfır bilgi. $n = \lvert V \rvert$ yazın, verimli bir $\mathcal{V}^*$ doğrulayıcısını ve $z$ tavsiyesini sabit tutun ve $T = \lvert E \rvert \cdot \lvert x \rvert$ olsun. $\mathcal{S}$ simülatörü $\mathcal{V}^*$'ın rastgele seçimlerini çeker ve ardından en çok $T$ deneme yapar. Bir denemede $\mathrm{Setup}$ ile yeni bir anahtar, düzgün dağılımlı bir $u'v'$ kenarı ve $u'$ ile $v'$ için birbirinden farklı renklerin düzgün dağılımlı bir ikilisini çeker. Bu renkleri iki kutuya, diğer bütün köşelerin kutularına da 1 rengini koyar. $\mathcal{V}^*$'ı anahtar ve kutular üzerinde çalıştırır. $\mathcal{V}^*$, $u'v'$'yü sorarsa simülatör bu iki kutuyu açar ve durur; aksi hâlde $\mathcal{V}^*$'ı geri koyar ve yeniden dener. $T$ başarısız denemeden sonra “başarısız” döndürür.

$\mathcal{S}$'yi, şu fark dışında aynı olan bir $\mathcal{S}'$ simülatörüyle karşılaştırın: $\mathcal{S}'$, $\chi$'yi bilir ve kutuları, her denemede yeni bir $\tau$ ile, dürüst ispatlayıcı gibi doldurur. $\mathcal{S}'$ içinde anahtar ve kutular $u'v'$ tahminine bağlı değildir. Bu yüzden bir deneme tam olarak $1/\lvert E \rvert$ olasılıkla başarılı olur. Başarılı bir denemede anahtarın, kutuların ve kenarın dağılımı gerçek turun dağılımıdır. Gerçekten de tahmin anahtardan ve kutulardan bağımsızdır, bu yüzden tahminin $\mathcal{V}^*$'ın cevabına eşit olması koşulu onların dağılımını değiştirmez. Açılan ikili, gerçek turdaki gibi $(\tau(\chi(u')), \tau(\chi(v')))$'dür. Demek ki $\mathcal{S}'$'nün çıktısı gerçek görünümden yalnızca bütün denemeler başarısız olduğunda, yani $(1 - 1/\lvert E \rvert)^T \le \exp(-T/\lvert E \rvert) = \exp(-\lvert x \rvert)$ olasılıkla farklıdır.

$\mathcal{S}$ ve $\mathcal{S}'$ içinde açılan iki kutu, birbirinden farklı renklerin düzgün dağılımlı bir ikilisini tutar; $\mathcal{S}'$ içinde bunun nedeni $\tau$'nun düzgün dağılması ve $\chi(u') \ne \chi(v')$ olmasıdır. Tek fark, hiç açılmayan $N = T(n - 2)$ kutudadır: $\mathcal{S}$'de 1 rengi, $\mathcal{S}'$'de $\tau(\chi(w))$ renkleri. $\mathcal{D}$, $\mathcal{S}$ ve $\mathcal{S}'$'nün çıktılarını $\Delta$ avantajıyla ayırt etsin (@def:secd-distinguisher). Tavsiyesi $(x, w, z)$ olan ve $T$ anahtarlı, her anahtar için $n - 2$ kutulu bir gizleyicilik oyununu oynayan bir $\mathcal{B}$ saldırganı kurun. $\mathcal{B}$ bütün tahminleri ve bütün $\tau$'ları çeker ve açılan kutuları anahtarlarla kendisi yapar. $N$ mesajlık iki listeyi belirtir, meydan okuyandan $N$ kutuyu alır, denemeleri $\mathcal{V}^*$ ile çalıştırır ve $\mathcal{D}$'nin cevabını döndürür. Çıktısı bir dünyada $\mathcal{S}$'ninki, diğerinde $\mathcal{S}'$'nünkidir. Her seferinde bir kutuyu değiştiren hibrit argüman (@thm:secd-hybrid), bir kutuya karşı avantajı en az $\Delta / (2N)$ olan bir saldırgan verir. Bu saldırgan diğer anahtarları kendisi çeker ve diğer kutuları anahtarlarla yapar. $N$, $\lvert x \rvert$ cinsinden polinom olduğundan ve kutular gizlediğinden $\Delta$ ihmal edilebilirdir. $\mathcal{S}'$ için sınırla birlikte, $\mathcal{S}$'nin çıktısı gerçek görünümden hesaplamalı olarak ayırt edilemez. Simülatörün süresi, $T$ çarpı $n$ kutunun ve $\mathcal{V}^*$'ın bir çalıştırmasının maliyetidir; bu da polinomdur.
:::

Teorem, hatası $1 - 1/\lvert E \rvert$ olan tek bir turdan söz eder. Art arda $k$ tur için hata, Kısım 9.1'in argümanı gereğince $(1 - 1/\lvert E \rvert)^k$'dir. Sıfır bilgi de korunur: tanımımız her doğrulayıcıya bir $z$ tavsiyesi verir ve tavsiyeyle, sıfır bilgi ispatları art arda çalıştırıldıklarında sıfır bilgili kalır [@goldreich2001, Kısım 4.3.4]. $k$ turun simülatörü tek turluk simülatörü $k$ kez çalıştırır ve $i$'inci turun tavsiyesi, ondan önceki turların görünümüdür.

::: example ex:zkpf-petersen (Petersen çizgesi için bir tur)
[[petersen-graph|Petersen çizgesinin]] köşeleri $\{1, 2, 3, 4, 5\}$ kümesinin 2 elemanlı alt kümeleridir ve ayrık olan ikisi komşudur (@def:graph-petersen). $\{1, 2\}$ alt kümesini 12 olarak yazın. 3 renkle bir boyama, 1'i içeren dört alt kümeye 1 rengini, 2'yi içerip 1'i içermeyen üç alt kümeye 2 rengini, 34, 35 ve 45'e 3 rengini verir. Ayrık iki alt küme farklı renkler alır. İkisi de 1 alsaydı 1 elemanı ortak olurdu, ikisi de 2 alsaydı 2 ortak olurdu. 3 rengini alan alt kümeler $\{3, 4, 5\}$ içindedir ve bu kümenin ayrık iki 2 elemanlı alt kümesi yoktur.

Örnek grupta ispatlayıcı $h = 4^{700} = 854$ anahtarını ve $1 \mapsto 2$, $2 \mapsto 3$, $3 \mapsto 1$ olan $\tau$ yeniden adlandırmasını çeker. $h$'yi ve on kutuyu gönderir. Doğrulayıcı 12'den 35'e giden kenarı sorar. İspatlayıcı 12'nin kutusunu $(m, r) = (2, 11)$, 35'in kutusunu $(1, 22)$ olarak açar. Victor $(4^{11}, 4^2 \cdot 854^{11}) = (81, 856)$ ve $(4^{22}, 4 \cdot 854^{22}) = (444, 1254)$ değerlerini kutularla karşılaştırır ve $2 \ne 1$ olduğunu kontrol eder. @fig:zkpf-coloring turu gösterir. Bu kadar küçük bir grupta logaritmaları herkes bulabilir, bu yüzden bu kutular hiçbir şey gizlemez; sayılar yalnızca adımları gösterir.

Çizgenin 15 kenarı vardır, bu yüzden bir turun hatası $14/15$'tir. $15/14$, 1'e yakın olduğundan çok tur gerekir: $(14/15)^k < 2^{-40}$ olan en küçük $k$, tam sayılarla kesin aritmetiğe göre $k = 402$'dir, çünkü $(14/15)^{401} \approx 9.65 \cdot 10^{-13}$ hâlâ $2^{-40} \approx 9.09 \cdot 10^{-13}$ değerinden büyüktür. @fig:zkpf-rounds bunu çizge izomorfizması ispatının 40 turuyla karşılaştırır.
:::

::: figure fig:zkpf-coloring {fig=c9-zkpf-coloring width=0.95}
(a) @ex:zkpf-petersen içindeki boyamayla Petersen çizgesi; her köşe rengini gösterir, adı yanındadır. (b) Doğrulayıcının bir turda gördüğü: on kutu. Sekizi kapalı kalır, sorulan 12-35 kenarının uçlarındaki ikisi ise yeniden adlandırılmış 2 ve 1 renkleriyle açıktır.
:::

::: figure fig:zkpf-rounds {fig=c9-zkpf-rounds width=0.95}
2'nin kuvvetleri ölçeğinde, $k$ turdan sonraki sağlamlık hatası. Çizge izomorfizması ispatı hatayı her turda yarıya indirir ve 40 turdan sonra $2^{-40}$'a ulaşır. Petersen çizgesinin 3 renkle boyaması için ispat hatayı $14/15$ ile çarpar ve 402 tur gerektirir; program $(14/15)^{402} < 2^{-40} \le (14/15)^{401}$ olduğunu kesin kesirlerle kontrol eder.
:::

## Verimli kontrolü olan bütün önermeler

Verimli bir algoritmanın kontrol ettiği bir $R$ bağıntısı olan herhangi bir $L$ kelime kümesi alın; öyle ki $x \in L$ olması, ancak ve ancak polinom uzunlukta bir $w$ için $(x, w) \in R$ ise sağlansın. Bu, sade sözlerle D14'ün NP sınıfıdır. Cook, formüllerin sağlanabilirliğinin böyle her problem kadar zor olduğunu gösterdi [@cook1971], Karp onu başka birçok probleme indirgedi [@karp1972] ve çizgelerin 3 renkle boyanması bunların arasındadır [@stockmeyer1973; @garey1979]. Bunlar birlikte, ancak ve ancak $x \in L$ ise $G_x$ 3 renkle boyanabilecek biçimde çizgelere giden verimli bir $x \mapsto G_x$ dönüşümü ve bir $w$ tanığından $G_x$'in 3 renkle bir boyamasına giden verimli bir dönüşüm verir. İspatlayıcı ve doğrulayıcı $G_x$'i ayrı ayrı hesaplar ve ispatlayıcı @alg:zkpf-coloring algoritmasını $w$'den elde ettiği boyamayla çalıştırır.

Sonuç, Goldreich, Micali ve Wigderson'ın teoremidir [@gmw1991]: kutular varsa, verimli kontrolü olan her önermenin hesaplamalı bir sıfır bilgi ispatı vardır. Kısım 9.3 gereğince kutular bir sözde rastgele üreteçten de gelebilir. Naor'un kutuları için doğrulayıcı her turda bir $\rho$ anahtarı çeker ve önce onu gönderir. Kutular her $\rho$ için gizler ve anahtarların $2^{-n}$ oranındaki bir kısmı dışında bağlayıcıdır; bu da turun sağlamlık hatasına en çok $2^{-n}$ ekler. İspat geneldir ve yavaştır. $G_x$ çizgesi $x$'ten çok daha büyüktür ve turlar çoktur. Bölümün geri kalanı, gruplar hakkındaki önermeler için verilen ve kısa olan ispatlara döner.

Turlar, bütün kutular tek bir mesajda ve her kopya için bir kenarla, bir kerede çalıştırılabilir mi? Sağlamlık hatası $(1 - 1/\lvert E \rvert)^k$ olarak kalır. Ama yukarıdaki simülatör bu paralel biçimde başarısız olur (@exr:zkpf-gmw-parallel). Hatanın ihmal edilebilir olmasına yetecek kadar çok kopya alın. Goldreich ve Krawczyk, NP'deki her problemin verimli bir rastgele algoritması olmadıkça, $\mathcal{V}^*$'ı yalnızca alt program olarak çalıştıran hiçbir simülatörün o zaman işleyemeyeceğini ispatladılar [@goldreichkrawczyk1996]. Holmgren, Lombardi ve Rothblum 2021'de paralel biçimin genel olarak sıfır bilgili olmadığını gösterdiler. Hatalı lineer denklemler üzerindeki bir problemin, hatalarla öğrenmenin zor olduğunu varsayarlar [@holmgren2021].

::: check chk:zkpf-coloring
1. İspatlayıcı neden her turda yeni bir $\tau$ yeniden adlandırması çeker? $\tau$ sabit olsaydı bir doğrulayıcı birçok turdan sonra ne öğrenebilirdi?
2. Bir çizgenin 3 kenarı vardır. Kaç tur sağlamlık hatasını $2^{-10}$'un altına indirir?
3. Sağlamlık ispatında kutular mükemmel bağlayıcı olmalıdır. Bir kutuyu iki biçimde açabilen bir ispatlayıcı nerede hile yapar?
:::
