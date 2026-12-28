---
title: Çözülebilir beşinci dereceden polinomlar
source: content/A5-galois-theory/09-quintic/05-quin-solvable.md
source_hash: "7a093879"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Q}$ üzerindeki bazı beşinci dereceden polinomlar köklerle çözülebilirdir. $x^5 - 2$ polinomu bunlardan biridir ve grubu $F_{20}$'dir (@prop:kumm-x5-minus-2). Bu kısım, indirgenemez bir beşinci dereceden polinomun sahip olabileceği bütün grupları bulur ve hangi polinomların çözülebilir olduğunu bu gruplardan okur.

## Geçişli alt gruplar

::: definition def:quin-transitive-subgroup (Geçişli alt grup)
$S_n$'nin $\{1, \dots, n\}$ üzerinde geçişli olarak etki eden bir $G$ alt grubuna **geçişli alt grup** (transitive subgroup) denir: her $i$ ve $j$ için $\sigma(i) = j$ olan bir $\sigma \in G$ vardır.
:::

::: lean def:quin-transitive-subgroup
:::

$n$ dereceli indirgenemez bir polinomun Galois grubu, kökler numaralandırıldıktan sonra $S_n$ içinde geçişli bir alt gruptur (@prop:ftgt-transitive). Kökleri yeniden numaralandırmak $G$ yerine bir $\pi G \pi^{-1}$ eşleniğini verir. Bu yüzden bir polinomun grubu, $S_n$ içinde eşleniklik farkıyla tanımlıdır.

$S_5$ içindeki alt grupları adlandırmak için noktaları $0, 1, 2, 3, 4$ diye numaralandırın ve onları $\mathbb{Z}/5$ elemanları olarak okuyun. $a \in (\mathbb{Z}/5)^\times$ ve $b \in \mathbb{Z}/5$ için $k \mapsto ak + b$ dönüşümleri, mertebesi 20 olan bir $F_{20}$ grubu oluşturur. Bu grup şu alt grupları içerir:

- $k \mapsto k + b$ ötelemeleri, $(0\ 1\ 2\ 3\ 4)$ ile üretilen bir $C_5$ devirli grubu;
- $k \mapsto \pm k + b$ dönüşümleri, mertebesi 10 olan bir $D_5$ dihedral grubu; bu, köşeleri $0, \dots, 4$ olan düzgün beşgenin simetrileridir;
- ötelemeler ve 4-devir $(1\ 2\ 4\ 3)$ olan $k \mapsto 2k$ ile üretilen $F_{20}$ grubunun tamamı.

::: theorem thm:quin-transitive-s5 ($S_5$ içindeki geçişli alt gruplar) {lean="none: the statement is a classification of subgroups of S_5 up to conjugacy, a computation left to a later pass"}
$S_5$ içindeki her geçişli alt grup, mertebeleri 5, 10, 20, 60 ve 120 olan $C_5$, $D_5$, $F_{20}$, $A_5$ ve $S_5$ gruplarından tek birine eşleniktir. İlk üçü çözülebilirdir, $A_5$ ve $S_5$ ise değildir.
:::

::: proof
$G$ geçişli olsun. 0'ın yörüngesi 5 noktalıdır, bu yüzden yörünge-sabitleyen teoremine (@thm:act-orbit-stabilizer) göre 5, $\lvert G\rvert$ sayısını böler. 25, 120'yi bölmediği için $G$'nin bir $P$ Sylow 5-alt grubunun mertebesi 5'tir ve $P$ bir 5-devir ile üretilir. $G$ yerine bir eşleniğini alarak $P = C_5$ varsayabiliriz. Üçüncü Sylow teoremine (@thm:syl-third) göre $G$'nin Sylow 5-alt gruplarının sayısı $n_5$, 5 modülünde 1'e denktir ve 24'ün bir böleni olan $\lvert G\rvert/5$ sayısını böler. Bu yüzden $n_5$ ya 1 ya da 6'dır.

$n_5 = 1$ olsun. O zaman $P$, $G$ içinde normaldir, bu yüzden $G$, $P$'nin $S_5$ içindeki normalleyeni $N$ içinde yer alır. $S_5$ grubunun 24 tane 5-devri vardır ve mertebesi 5 olan her alt grupta dört tane bulunur. Dolayısıyla böyle 6 alt grup vardır. Hepsi birbirine eşleniktir (@thm:syl-second), bu yüzden $N$'nin indeksi 6 ve mertebesi 20'dir. Her $k \mapsto ak + b$ dönüşümü, eşleme altında ötelemeleri ötelemelere götürür, bu yüzden $F_{20} \subseteq N$ olur ve mertebeler $N = F_{20}$ sonucunu verir. $F_{20}/C_5$ bölüm grubu, $k \mapsto 2k$ dönüşümünün görüntüsüyle üretilen, mertebesi 4 olan devirli bir gruptur. Bu yüzden $C_5$ ile $F_{20}$ arasındaki alt gruplar, indeksleri 4, 2 ve 1 olan $C_5$, $D_5$ ve $F_{20}$'dir.

$n_5 = 6$ olsun. $n_5$ bir indeks olduğu için 6, $\lvert G\rvert$ sayısını böler. 5 ile birlikte bu, $30 \mid \lvert G\rvert$ verir, yani $\lvert G\rvert$ 30, 60 ya da 120'dir. Mertebesi 60 olan bir alt grubun indeksi 2'dir, bu yüzden normaldir ve $A_5$'tir (@cor:alt-normal-sn). $\lvert G\rvert = 30$ ise $G \cap A_5$ grubunun mertebesi 30 ya da 15'tir. Mertebe 30, $A_5$ içinde indeks 2 demektir ve basit grup $A_5$'in (@thm:alt-a5-simple) normal bir alt grubunun indeksi 2 olamaz. Mertebesi 15 olan bir grup Sylow teoremlerine göre devirlidir ve $A_5$ içinde mertebesi 15 olan eleman yoktur. Bu yüzden $\lvert G\rvert = 30$ olamaz.

Beş grubun mertebeleri farklıdır, bu yüzden hiçbir ikisi eşlenik değildir. $F_{20}$ içinde $\{e\} \subseteq C_5 \subseteq F_{20}$ zincirinin bölüm grupları $C_5$ ve $C_4$ değişmeli olduğundan $F_{20}$ ve alt grupları çözülebilirdir. $A_5$ ve $S_5$ çözülebilir değildir (@thm:solv-sn).
:::

@fig:quin-s5-transitive beş grubu, bir kökün sabit cisimlerinin dereceleriyle birlikte çiziyor. $\alpha$ bir kök ve $G$ grup ise $\mathbb{Q}(\alpha)$ cisminin derecesi 5'tir ve parçalanma cismi $L$'nin derecesi $\lvert G\rvert$'dir. Bu yüzden $[L : \mathbb{Q}(\alpha)]$ değeri 1, 2, 4, 12 ya da 24 olur.

::: figure fig:quin-s5-transitive {fig=a5-quin-s5-transitive width=0.9}
$S_5$ içindeki beş geçişli alt grup, eşleniklik farkıyla ve kapsama sırasına göre. Her grubun yanında mertebesi ve o gruba sahip bir beşinci dereceden polinom için $[L : \mathbb{Q}(\alpha)]$ derecesi yazılıdır. Gölgeli üç grup $F_{20}$ içindedir ve çözülebilirdir. $A_5$ ve $S_5$ değildir.
:::

::: proposition prop:quin-f20-solvable (Çözülebilir beşinci dereceden polinomlar) {lean="none: the statement needs Galois's criterion in both directions, and Mathlib proves only one"}
$f \in \mathbb{Q}[x]$, 5. dereceden indirgenemez bir polinom olsun. O zaman $f$, ancak ve ancak Galois grubu $F_{20}$'nin bir alt grubuna eşlenikse köklerle çözülebilirdir.
:::

::: proof
@thm:kumm-criterion gereğince $f$, ancak ve ancak $G$ grubu çözülebilir ise köklerle çözülebilirdir. @thm:quin-transitive-s5 gereğince $G$ beş gruptan birine eşleniktir ve bunlardan çözülebilir olanlar $C_5$, $D_5$ ve $F_{20}$'dir, yani $F_{20}$ içinde yer alanlar.
:::

## Üç çözülebilir beşinci dereceden polinom

$x^5 - 2$ polinomunun grubu $F_{20}$'dir, yani en büyük çözülebilir durumdur (@prop:kumm-x5-minus-2). Kökleri $\alpha = \sqrt[5]{2}$ ve $\zeta = e^{2\pi i/5}$ için $\alpha\zeta^k$ sayılarıdır. $\alpha\zeta^k$ kökünü $k \in \mathbb{Z}/5$ ile numaralandırın. $\alpha \mapsto \alpha\zeta^b$ ve $\zeta \mapsto \zeta^a$ olan otomorfizma $k$ kökünü $ak + b$ köküne gönderir. Bu, $F_{20}$ içinde bir elemandır.

$h = x^5 + x^4 - 4x^3 - 3x^2 + 3x + 1$ polinomunun $k = 1, \dots, 5$ için $c_k = 2\cos(2\pi k/11)$ biçiminde beş gerçek kökü vardır. Bu polinom, $\zeta_{11} = e^{2\pi i/11}$ olmak üzere $c_1 = \zeta_{11} + \zeta_{11}^{-1}$ sayısının $\mathbb{Q}$ üzerindeki minimal polinomudur. Parçalanma cismi $\mathbb{Q}(c_1)$, $\mathbb{Q}(\zeta_{11})$ siklotomik cisminin 5. dereceden gerçek alt cismidir ve grubu $(\mathbb{Z}/11)^\times$ grubunun $\{\pm 1\}$ ile bölümüdür. Bu bölüm grubu, mertebesi 5 olan devirli bir gruptur, yani $h$ polinomunun grubu $C_5$'tir. $\zeta_{11} \mapsto \zeta_{11}^2$ otomorfizması $c_k$'yi $c_{2k}$'ye gönderir; burada $c_{-k} = c_k$ olarak okunur. Yani indeksleri $1 \to 2 \to 4 \to 3 \to 5 \to 1$ biçiminde, bir 5-devir ile hareket ettirir (@fig:quin-cos11).

::: figure fig:quin-cos11 {fig=a5-quin-cos11 width=0.95}
$x^5 + x^4 - 4x^3 - 3x^2 + 3x + 1$ polinomu. Solda: grafiği ve $2\cos(2\pi k/11)$ biçimindeki beş gerçek kökü. Sağda: karmaşık eşlenik alma ile çiftlere ayrılmış on birinci dereceden birim kökler; $\zeta = e^{2\pi i/11}$ için $c_k = \zeta^k + \zeta^{-k}$. $\zeta \mapsto \zeta^2$ dönüşümü beş çifti $1 \to 2 \to 4 \to 3 \to 5$ biçiminde döndürür.
:::

Üçüncü örnek $f = x^5 - 5x + 12$ polinomudur. Bu polinom indirgenemezdir, çünkü $f(x - 2) = x^5 - 10x^4 + 40x^3 - 80x^2 + 75x - 10$ polinomu 5 asalına göre bir Eisenstein polinomudur. $-1.8421$ civarında tek bir gerçek kökü ve gerçek olmayan iki kök çifti vardır. Diskriminantı (@def:cgal-discriminant) $64\,000\,000 = 8000^2$'dir, yani bir karedir ve grubu, @ex:cgal-sextic-four örneğinde diskriminantın ve altıncı dereceden rezolventin gösterdiği gibi, $D_5$'tir. Bu yüzden bu beşinci dereceden polinom köklerle çözülebilirdir, ancak köklerini yazmak bir sayfa dolusu iç içe kök gerektirir.

Burada karmaşık eşlenik alma iki transpozisyonun çarpımıdır. Bir 5-devirle birlikte $S_5$'i değil, $D_5$'i üretir. Bu yüzden @thm:quin-prime-two-nonreal içindeki “gerçek olmayan tam iki kök” varsayımı gereklidir.

## Galois'nın asal derece ölçütü

Galois, asal dereceler için grup adları kullanmayan bir test verdi [@galois1846]. Bunu 5. derece için ispatlayalım.

::: theorem thm:quin-galois-prime (5. derece için Galois'nın ölçütü) {lean="none: the statement needs Galois's criterion in both directions, and Mathlib proves only one"}
$f \in \mathbb{Q}[x]$, parçalanma cismi $L$ olan 5. dereceden indirgenemez bir polinom olsun. Aşağıdakiler denktir.

1. $f$, $\mathbb{Q}$ üzerinde köklerle çözülebilirdir.
2. $f$'nin birbirinden farklı her $\alpha$ ve $\beta$ kökü için $L = \mathbb{Q}(\alpha, \beta)$ olur.
3. $f$'nin birbirinden farklı bazı $\alpha$ ve $\beta$ kökleri için $L = \mathbb{Q}(\alpha, \beta)$ olur.
:::

::: proof
$G$, kökler üzerinde etki eden grup olsun. (1)'i varsayın. @prop:quin-f20-solvable gereğince kökleri $\mathbb{Z}/5$ ile, $G \subseteq F_{20}$ olacak biçimde numaralandırabiliriz. $k \neq l$ olan iki sabit noktası bulunan bir $k \mapsto ak + b$ dönüşümü için $a(k - l) = k - l$ olur, yani $a = 1$ ve sonra $b = 0$ çıkar. Bu yüzden $G$ içinde yalnızca birim eleman iki kökü sabit bırakır. Temel teoreme (@thm:ftgt-fundamental) göre $G$'nin $\mathbb{Q}(\alpha, \beta)$ cismini sabit bırakan alt grubu, $\alpha$ ve $\beta$'yı sabit bırakan elemanların kümesidir ve bu küme $\{e\}$'dir. Bu yüzden $\mathbb{Q}(\alpha, \beta) = L$ olur; bu (2)'dir.

(2), (3)'ü hemen verir. (3)'ü varsayın. $\beta$, $\mathbb{Q}(\alpha)$ üzerinde 4. dereceden $f/(x - \alpha)$ polinomunun bir kökü olduğundan $[L : \mathbb{Q}] = [\mathbb{Q}(\alpha, \beta) : \mathbb{Q}(\alpha)]\,[\mathbb{Q}(\alpha) : \mathbb{Q}] \le 4 \cdot 5 = 20$ olur. Bu yüzden $\lvert G\rvert \le 20$ ve @thm:quin-transitive-s5 gereğince grup, eşleniklik farkıyla $C_5$, $D_5$ ya da $F_{20}$'dir. Grup çözülebilirdir, bu da (1)'i verir.
:::

$x^5 - 4x + 2$ için $\mathbb{Q}(\alpha, \beta)$ cisminin derecesi 20, $L$'nin derecesi ise 120'dir. Çözülebilir durumda her kök, diğer herhangi iki kökün bir rasyonel fonksiyonudur. Galois aynısını her $p$ asal derecesi için ispatladı; bu durumda $F_{20}$ yerine, $\mathbb{Z}/p$ üzerindeki $k \mapsto ak + b$ dönüşümlerinin mertebesi $p(p - 1)$ olan grubu gelir.

::: check chk:quin-solvable
1. $D_5$ elemanlarını $\mathbb{Z}/5$ üzerinde $k \mapsto \pm k + b$ dönüşümleri olarak listeleyin ve $k \mapsto -k$ dönüşümünü devir gösterimiyle yazın.
2. $S_5$ içinde $\{1, 2, 3, 4\}$ üzerinde etki eden $S_4$ neden $S_5$'in geçişli bir alt grubu değildir?
3. İndirgenemez bir beşinci dereceden polinomun grubunun mertebesi 10'dur. Bu polinom köklerle çözülebilir mi? İki kök için $L = \mathbb{Q}(\alpha, \beta)$ olur mu?
:::
