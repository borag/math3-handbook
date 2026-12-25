---
title: Galois grubu
source: content/A5-galois-theory/06-galois-fundamental-theorem/01-ftgt-group.md
source_hash: "eb1e2026"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, her $L/K$ genişlemesine, $K$'yı sabit bırakan otomorfizmaların $\operatorname{Aut}(L/K)$ grubunu eşlemişti. $L$ bir parçalanma cismi olduğunda grup kökleri permüte eder ve köklerin bir permütasyonu otomorfizmayı belirler (@prop:splf-roots-permuted). Bu bölüm, grubun olabildiğince büyük olduğu genişlemeleri inceler. Bir adla ve bölümün sürekli döneceği dört örnekle başlıyoruz.

## Bir genişlemenin grubu

::: definition def:ftgt-galois-group (Galois grubu)
$L/K$ sonlu bir genişleme olsun. $L/K$ genişlemesinin **Galois grubu** (Galois group), $L$'nin $K$'nın her elemanını sabit bırakan cisim otomorfizmalarının, bileşke işlemiyle oluşturduğu
$$ \operatorname{Gal}(L/K) = \operatorname{Aut}(L/K) $$
grubudur.
:::

::: lean def:ftgt-galois-group
:::

Bu ad çoğunlukla $L/K$ bir Galois genişlemesi olduğunda kullanılır. Galois genişlemesi @sec:ftgt-galois kısmında tanımlanır ve bazı kitaplar adı başka hiçbir durumda kullanmaz. Diğer genişlemeler için grup, pek bir şey söyleyemeyecek kadar küçüktür. $L = \mathbb{Q}(\sqrt[3]{2})$ için $[L : \mathbb{Q}] = 3$ olduğu hâlde grup aşikârdır (@ex:splf-cbrt2-trivial). @prop:sepn-aut-equality gereğince her zaman $\lvert\operatorname{Gal}(L/K)\rvert \le [L : K]$ olur. Eşitlik ancak ve ancak $L/K$ normal ve ayrılabilir ise sağlanır.

$\operatorname{Gal}(L/K)$'nın bir elemanı, skalerleri sabit bıraktığı için $L$'nin $K$ üzerinde bir vektör uzayı olarak doğrusal bir dönüşümüdür. Aynı zamanda çarpımlara saygı gösterir. Yani hem bir halka otomorfizmasıdır hem de $K$-doğrusal bir dönüşümdür ve iki bakış da yararlıdır. Doğrusal bakış, $\lvert\operatorname{Gal}(L/K)\rvert \le [L : K]$ sınırına, Dedekind'in bağımsızlık teoremiyle ikinci bir ispat verir (@exr:ftgt-dedekind-embeddings).

## Bir polinomun grubu

Uygulamadaki Galois gruplarının çoğu bir polinomdan gelir. Parçalanma cismi izomorfizma farkıyla tek olduğu için grup da öyledir.

::: definition def:ftgt-poly-group (Bir polinomun Galois grubu)
$f \in K[x]$ ayrılabilir bir polinom ve $L$, $f$'nin $K$ üzerindeki bir parçalanma cismi olsun. $\operatorname{Gal}(f) = \operatorname{Gal}(L/K)$ grubuna $f$'nin $K$ üzerindeki Galois grubu, kısaca **polinomun Galois grubu** (Galois group of a polynomial) denir. Cisim önemli olduğunda $\operatorname{Gal}_K(f)$ yazarız.
:::

::: lean def:ftgt-poly-group
:::

Başka bir $L'$ parçalanma cismi izomorf bir grup verir: @thm:splf-uniqueness gereğince $K$ üzerinde bir $\varphi \colon L \to L'$ izomorfizması vardır ve $\sigma \mapsto \varphi\sigma\varphi^{-1}$, $\operatorname{Gal}(L/K)$'dan $\operatorname{Gal}(L'/K)$'ya bir izomorfizmadır.

$f$'nin $L$ içindeki köklerini $\alpha_1, \dots, \alpha_n$ diye numaralandırın. Her $\sigma \in \operatorname{Gal}(f)$ bir kökü bir köke gönderir, dolayısıyla $\{1, \dots, n\}$ kümesinin öyle bir $\pi_\sigma$ permütasyonu vardır ki
$$ \sigma(\alpha_i) = \alpha_{\pi_\sigma(i)}, \qquad i = 1, \dots, n . $$
@prop:splf-roots-permuted önermesinin 3. maddesine göre $\sigma \mapsto \pi_\sigma$, $\operatorname{Gal}(f) \to S_n$ için birebir bir homomorfizmadır. Yani $\operatorname{Gal}(f)$ köklerin bir permütasyon grubudur ve mertebesi $n!$'i böler. Köklerin başka bir numaralandırılması görüntüyü $S_n$ içinde bir eşlemeyle değiştirir, bu yüzden görüntü eşleniklik farkıyla tanımlıdır.

Grup, kökler kümesi üzerinde etki eder ve bu etkinin yörüngeleri vardır (A3, @def:act-orbit). Yörüngeler, indirgenemez çarpanların kökleridir.

::: proposition prop:ftgt-transitive (İndirgenemez, geçişli demektir)
$f \in K[x]$, $n$ dereceli ayrılabilir bir polinom olsun. Kökleri bir $L$ parçalanma cisminde $\alpha_1, \dots, \alpha_n$ ve $G = \operatorname{Gal}(f)$ olsun.

1. $g$, $f$'nin $K[x]$ içinde indirgenemez bir çarpanı ise $g$'nin kökleri $G$'nin tek bir yörüngesini oluşturur.
2. $f$, ancak ve ancak $G$, $f$'nin kökleri üzerinde geçişli etki ediyorsa $K$ üzerinde indirgenemezdir.
3. $f$ indirgenemez ise $n$, $\lvert G\rvert$'yi böler.
:::

::: proof
1. $\alpha, \beta$, $g$'nin kökleri olsun. @thm:splf-extension gereğince $K$ üzerinde $\alpha \mapsto \beta$ olacak biçimde bir $K(\alpha) \to K(\beta)$ izomorfizması vardır. $L$, $f$'nin hem $K(\alpha)$ hem $K(\beta)$ üzerinde bir parçalanma cismidir, bu yüzden @thm:splf-uniqueness gereğince bu izomorfizma $L$'nin bir $\sigma$ otomorfizmasına genişler. $\sigma$ $K$'yı sabit bırakır, yani $\sigma \in G$ ve $\sigma(\alpha) = \beta$. Demek ki $g$'nin kökleri aynı yörüngede yer alır. Tersine, her $\sigma \in G$, $g$'nin bir kökünü $g$'nin bir köküne gönderir (@prop:splf-roots-permuted). Dolayısıyla yörünge tam olarak $g$'nin kökleri kümesidir.
2. $f$ indirgenemez ise madde 1, $g = f$ için etkinin geçişli olduğunu söyler. Şimdi $g, h$ pozitif dereceli olmak üzere $f = gh$ olduğunu varsayalım ve $g_1$, $g$'nin indirgenemez bir çarpanı olsun. Madde 1'e göre $g_1$'in kökleri bir yörünge oluşturur. $f$ ayrılabilir olduğu için $h$'nin kökleri $g_1$'in kökü değildir. Bu yüzden yörünge köklerin tamamı değildir ve etki geçişli değildir.
3. Yörünge-sabitleyen teoremi (A3, @thm:act-orbit-stabilizer) gereğince $\lvert G\rvert$, $\alpha_1$'in sabitleyeninin mertebesinin $n$ katıdır.
:::

::: lean prop:ftgt-transitive
:::

Yani bir [[transitive-action|geçişli]] permütasyon grubu, indirgenemez bir polinomun işaretidir. @ex:rcc-quartic örneğindeki $f = x^4 - x - 1$ için grup, $S_4$'ün geçişli bir alt grubudur ve mertebesi 4'ün katıdır. Bölüm 10 bunun $S_4$'ün tamamı olduğunu bulur.

::: pitfall pit:ftgt-transitive-not-all (Geçişli olmak, bütün permütasyonlar olmak demek değildir)
Köklerin geçişli bir permütasyon grubu, $S_n$'den çok daha küçük olabilir. $\mathbb{Q}$ üzerinde indirgenemez bir dördüncü derece polinom olan $x^4 + 1$ için grubun mertebesi 24 değil, 4'tür (@ex:splf-x4-plus-1). Elemanları $\zeta_8$'i $k = 1, 3, 5, 7$ için $\zeta_8^k$'ye gönderir ve $k^2 \equiv 1 \pmod 8$ olduğundan her elemanın mertebesi en çok 2'dir, grup $V_4$'tür. Birim olmayan her eleman dört kökü de yerinden oynatır.
:::

## Dört örnek

Aşağıdaki dört grup, bölümün her kısmında geri gelir.

::: example ex:ftgt-four-groups (Dört Galois grubu)
1. $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$, $(x^2 - 2)(x^2 - 3)$ polinomunun parçalanma cismidir. Grubu Klein dörtlü grubu $V_4$'tür (@ex:splf-v4). $\sqrt 2 \mapsto -\sqrt 2$, $\sqrt 3 \mapsto \sqrt 3$ olan otomorfizmaya $\sigma$, $\sqrt 2 \mapsto \sqrt 2$, $\sqrt 3 \mapsto -\sqrt 3$ olana $\tau$ deriz. O zaman $V_4 = \{1, \sigma, \tau, \sigma\tau\}$ olur. Polinom indirgenebilirdir ve grubun dört kök üzerinde $\{\pm\sqrt 2\}$ ve $\{\pm\sqrt 3\}$ olmak üzere iki yörüngesi vardır.
2. $\theta = \sqrt[3]{2}$ ve $\omega = e^{2\pi i/3}$ olmak üzere $L = \mathbb{Q}(\theta, \omega)$, $x^3 - 2$ polinomunun parçalanma cismidir. Grubu $S_3$'ün tamamıdır. Bu grubu $\rho \colon \theta \mapsto \omega\theta$, $\omega \mapsto \omega$ ile karmaşık eşlenik alma $\kappa$ üretir (@prop:splf-cbrt2-s3). Grup, $\theta, \omega\theta, \omega^2\theta$ köklerine bir üçgenin simetrileri gibi etki eder (@fig:splf-s3-triangle).
3. $L = \mathbb{F}_{p^n}$, $p^n$ elemanlı sonlu cisimdir ve $\mathbb{F}_p$ üzerinde ele alınır. Bölüm 5, $L$'nin kökleri birbirinden farklı olan $x^{p^n} - x$ polinomunun parçalanma cismi olduğunu ve grubunun $n$ mertebeli devirli grup olduğunu gösterir. Grubu $a \mapsto a^p$ Frobenius dönüşümü üretir.
4. $\zeta = e^{2\pi i/7}$ olmak üzere $L = \mathbb{Q}(\zeta)$, $x^7 - 1$ polinomunun parçalanma cismidir. Grubu, 6 mertebeli devirli grup olan $(\mathbb{Z}/7)^\times$ tersinir elemanlar grubudur. İspat aşağıdadır.
:::

::: example ex:ftgt-zeta7 (Yedinci birim köklerin grubu)
$\zeta = e^{2\pi i/7}$ ve $L = \mathbb{Q}(\zeta)$ olsun. $x^7 - 1$ polinomunun kökleri $\zeta^k$ kuvvetleridir, bu yüzden $L$ onun parçalanma cismidir. $\zeta$, $1 + x + \dots + x^6$ polinomunun bir köküdür. $\zeta$'nın $\mathbb{Q}$ üzerindeki derecesi @lem:rcc-prime-power gereğince 6'dır, dolayısıyla bu polinom onun minimal polinomudur ve $[L : \mathbb{Q}] = 6$ olur. Bir $\sigma$ otomorfizması $\zeta$'yı bu polinomun bir köküne gönderir, yani bir $a \in \{1, \dots, 6\}$ için $\sigma(\zeta) = \zeta^a$ olur ve $a$, $\sigma$'yı belirler. Bu otomorfizmayı $\sigma_a$ ile gösterin.

$x^7 - 1$ polinomunun kökleri birbirinden farklı olduğu için @thm:splf-aut-bound, $\lvert\operatorname{Gal}(L/\mathbb{Q})\rvert = 6$ verir. Yani altı $\sigma_a$'nın hepsi vardır. Bileşkeleri $\sigma_a\sigma_b(\zeta) = \sigma_a(\zeta^b) = \zeta^{ab}$ olur, dolayısıyla $\sigma_a \mapsto a \bmod 7$, $(\mathbb{Z}/7)^\times$ grubuna bir izomorfizmadır. 3'ün 7 modülündeki kuvvetleri $3, 2, 6, 4, 5, 1$'dir, yani grup devirlidir ve $\sigma_3$ ile üretilir.
:::

Dört grubun mertebeleri 4, 6, $n$ ve 6'dır ve her durumda mertebe $[L : K]$ derecesine eşittir. Bu genişlemeleri Galois yapan şey bu eşitliktir ve @sec:ftgt-galois onu dört denk tanımdan biri olarak alır. İlk iki örnekte grubu, $L$'nin her seferinde bir üretecini yerinden oynatan otomorfizmalar üretir. Son ikisinde grubu tek bir eleman üretir, bu yüzden her alt grup devirlidir ve mertebenin her böleni için tek bir alt grup vardır.

::: pitfall pit:ftgt-depends-on-base (Grup, taban cisme bağlıdır)
$\operatorname{Gal}(f)$, $f$'nin üzerinde alındığı $K$ cismine bağlıdır. $\mathbb{Q}$ üzerinde $x^2 - 3$ polinomunun grubu $\mathbb{Z}/2$'dir. $\mathbb{Q}(\sqrt 3)$ üzerinde aynı polinom parçalanır ve grubu aşikârdır. $\mathbb{Q}(\omega)$ üzerinde $x^3 - 2$ polinomunun grubu, $\kappa$ $\omega$'yı yerinden oynattığı için $S_3$ değil, $\langle\rho\rangle \cong \mathbb{Z}/3$'tür.
:::

::: check chk:ftgt-group
1. $\operatorname{Gal}_{\mathbb{Q}}(x^2 + 1)$ nedir ve köklere nasıl etki eder? $\operatorname{Gal}_{\mathbb{R}}(x^2 + 1)$ nedir?
2. $\zeta = e^{2\pi i/7}$ için $\operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q})$ içinde karmaşık eşlenik alma hangi $\sigma_a$'dır? Mertebesi kaçtır?
3. $(x^2 - 2)(x^2 - 3)$ polinomu indirgenebilirdir. @prop:ftgt-transitive bunu nasıl görür?
:::
