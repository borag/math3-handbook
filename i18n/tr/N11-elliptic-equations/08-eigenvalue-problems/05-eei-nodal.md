---
title: "Özfonksiyonların sıfır olduğu yerler"
source: content/N11-elliptic-equations/08-eigenvalue-problems/05-eei-nodal.md
source_hash: "c7185a11"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek işaretli bölgeler

Titreşen bir zarın üzerine kum serpin. Kum, hareketsiz kalan çizgilere gider ve bunlar düğüm kümesini oluşturur (@def:psv-nodal). Bu çizgiler zarı parçalara keser. Zar bir parçada yukarı giderken bitişiğindekinde aşağı gider. Kaç parça olabilir?

::: definition def:eei-nodal-domain (Düğüm bölgeleri)
$u$, bir $U$ açık kümesi üzerinde sürekli bir fonksiyon olsun. $u$'nun bir **düğüm bölgesi** (nodal domain), $\{ x \in U : u(x) \ne 0 \}$ kümesinin bir bağlantılı bileşenidir.
:::

Bir düğüm bölgesi açıktır ve $u$ onun üzerinde tek işaretlidir. $(0, 1)$ üzerinde $\sin k \pi x$ fonksiyonunun $k$ düğüm bölgesi vardır ve bu fonksiyon $\lambda_k$ için özfonksiyondur. Düzlemde sayı artık $k$'ye eşit değildir, ama kuralın bir yarısı doğru kalır.

İspatın fikri $u$'nun parçalarını deneme fonksiyonları olarak kullanmaktır. Demek ki bunlara izin olduğunu bilmeliyiz.

::: lemma lem:eei-piece (Bir fonksiyonun bir parçası)
$U$ sınırlı olsun, $u \in H_0^1(U)$, $U$'da sürekli olsun ve $N$, $u$'nun bir düğüm bölgesi olsun. O zaman $u \mathbf{1}_N \in H_0^1(U)$'dur ve zayıf gradyanı $\mathbf{1}_N \nabla u$'dur.
:::

::: proof
$N$'de $u > 0$ olsun. Değilse $-u$'yu alın. $\varepsilon > 0$ için $v = (u - \varepsilon)_+ \mathbf{1}_N$ ve $F = \{ x \in N : u(x) \ge \varepsilon \}$ olsun. Bu küme $U$'da kapalıdır: $x_j \in F$ ve $x_j \to x \in U$ olsun. O zaman $u(x) \ge \varepsilon$'dur, dolayısıyla $x$ bir düğüm bölgesindedir. Bu bölge açıktır, dolayısıyla büyük $j$ için $x_j$'yi içerir ve $N$'dir.

$N$ ve $U \setminus F$ açık kümeleri $U$'yu örter. Birincisinde $v = (u - \varepsilon)_+$, ikincisinde $v = 0$'dır. Demek ki $v$'nin zayıf gradyanı $\mathbf{1}_N \mathbf{1}_{\{u > \varepsilon\}} \nabla u$'dur; bu, önce desteği iki kümeden birinde olan test fonksiyonları için, sonra birimin bir ayrışımıyla hepsi için geçerlidir. Bu yüzden $v \in H^1(U)$'dur. $0 \le v \le u_+ \in H_0^1(U)$ olduğundan @prop:esb-zero-rules önermesinin 3. maddesi $v \in H_0^1(U)$ verir. $\varepsilon \to 0$ için $v$ fonksiyonları ve gradyanları $L^2(U)$'da $u \mathbf{1}_N$ ve $\mathbf{1}_N \nabla u$'ya yakınsar.
:::

$u$, $-\Delta$'nın $\lambda$ için bir özfonksiyonu olsun. Zayıf denkleme $v = u \mathbf{1}_N$ koyarız ve şunu elde ederiz:
$$ \int_N |\nabla u|^2 \, dx = \lambda \int_N u^2 \, dx . $$ {#eq:eei-piece}
Demek ki her parçanın Rayleigh bölümü fonksiyonun tümününkiyle aynıdır.

::: theorem thm:eei-courant (Courant düğüm bölgesi teoremi)
$U$ sınırlı, açık ve bağlantılı olsun ve $u$, $U$'da $-\Delta$'nın sıfır sınır değerleriyle $\lambda_k$ özdeğeri için bir özfonksiyonu olsun. O zaman $u$'nun en çok $k$ düğüm bölgesi vardır.
:::

::: proof
$\lambda = \lambda_k$ olsun. Bu değere sahip en küçük $k$'yi alabiliriz, dolayısıyla $i < k$ için $\lambda_i < \lambda$'dır. $u$'nun en az $k + 1$ düğüm bölgesi $N_1, \dots, N_{k+1}$ olduğunu varsayın. $j \le k$ olan $u_j = u \mathbf{1}_{N_j}$ fonksiyonları doğrusal bağımsızdır. Demek ki $L^2(U)$'da $\varphi_1, \dots, \varphi_{k-1}$'e dik bir $w = \sum_{j=1}^k \alpha_j u_j \ne 0$ fonksiyonu vardır: bunlar $k$ sayı için $k - 1$ doğrusal denklemdir.

@lem:eei-piece gereğince $w \in H_0^1(U)$'dur. Parçaların destekleri ayrıktır, dolayısıyla @eq:eei-piece, $\lVert \nabla w \rVert^2 = \lambda \lVert w \rVert^2$ verir. $w = \sum_i c_i \varphi_i$ olsun. Burada $i < k$ için $c_i = 0$'dır ve @thm:eei-spectrum teoreminin 2. maddesi şunu verir:
$$ \sum_{i \ge k} (\lambda_i - \lambda) \, c_i^2 = 0 . $$
Bütün terimler $\ge 0$'dır. Demek ki $\lambda_i > \lambda$ olan her $i$ için $c_i = 0$'dır ve $w$, $\lambda$ için bir özfonksiyondur.

Ama $N_{k+1}$ açık kümesi üzerinde $w = 0$'dır. $e^{\sqrt\lambda \, s} \, w(x)$ fonksiyonu $U \times \mathbb{R}$ üzerinde harmoniktir, çünkü $\partial_s^2$, $\lambda$ çarpanını verir ve $\Delta w = -\lambda w$'dir. @prop:plp-analytic gereğince her noktanın yakınında Taylor serisinin toplamıdır. Demek ki bütün türevleriyle birlikte sıfır olduğu noktaların kümesi açıktır. Aynı zamanda kapalıdır ve $N_{k+1} \times \mathbb{R}$'yi içerir. $U \times \mathbb{R}$ bağlantılı olduğundan $U$'da $w = 0$'dır. Bu bir çelişkidir.
:::

Bu, **Courant düğüm bölgesi teoremi**dir (Courant's nodal domain theorem). Son adıma *tek türlü devam* denir: küçük bir yuvar üzerinde $0$ olan bir çözüm her yerde $0$'dır. $-\Delta$ operatörünü kullandığımız yer burasıdır. @sec:eei-symmetric kısmının, $A$'sı pürüzlü olan operatörleri için bu adım elimizde değildir. Özfonksiyonlar yine süreklidir (Bölüm 9) ve min-max formülü yine bir sınır verir. $\lambda_k = \dots = \lambda_{k+r-1} < \lambda_{k+r}$ olduğunu varsayın. Bu değer için bir özfonksiyonun $k + r$ düğüm bölgesi olsaydı parçaların gerdiği uzayın boyutu $k + r$ ve oranları $\le \lambda_k$ olurdu, dolayısıyla $\lambda_{k+r} \le \lambda_k$ olurdu. Bu yüzden en çok $k + r - 1$ düğüm bölgesi vardır.

$k = 1$ için teorem tek bir düğüm bölgesi verir, dolayısıyla $\varphi_1$ tek işaretlidir. $k = 2$ için tam olarak iki tane verir (@exr:eei-second).

## Tek bir ton, birkaç resim

::: example ex:eei-square-ten (Bir karenin 10 özdeğeri)
$(0, \pi)^2$ üzerinde özdeğerler $j^2 + k^2 = 2, 5, 5, 8, 10, 10, \dots$'dur, dolayısıyla $\lambda_5 = \lambda_6 = 10$'dur. Şunu alın:
$$ u_t = \sin x \sin 3y + t \, \sin 3x \sin y = \sin x \sin y \, \big( 1 + 2 \cos 2y + t \, (1 + 2 \cos 2x) \big) . $$ {#eq:eei-square-ten}
İkinci biçim $\sin 3y = \sin y \, (1 + 2 \cos 2y)$'yi kullanır. $t = 0$ için düğüm kümesi iki doğrudan oluşur ve $3$ düğüm bölgesi vardır. $t = 1$ için sınırla buluşmayan $\cos 2x + \cos 2y = -1$ kapalı eğrisidir. $2$ bölge bırakır. $t = -1$ için $\cos 2x = \cos 2y$'dir, yani $4$ bölgeyle iki köşegendir. Teorem gereğince sınır $5$'tir. Bu ailedeki hiçbir fonksiyon ona ulaşmaz. Sayı $t = \frac13$'te değişir: $0 \le t \le \frac13$ için düğüm çizgileri $x = 0$ ve $x = \pi$ kenarlarında biter, $\frac13 < t < 3$ için ise sınırla buluşmaz (@fig:eei-nodal).
:::

::: figure fig:eei-nodal {fig=n11-eei-nodal width=0.95}
@eq:eei-square-ten içindeki $u_t$ fonksiyonlarının $t$'nin altı değeri için düğüm çizgileri. Hepsi $10$ özdeğerine aittir. Her karenin altındaki sayı, @alg:eei-nodal ile sayılmış düğüm bölgelerinin sayısıdır.
:::

::: pitfall pit:eei-courant (Teoremi yanlış okumanın üç yolu)
$k$ sayısı, katlılıkla birlikte listedeki yerdir. $10$ özdeğeri için yer $6$ değil $5$'tir, yani ilkidir. İkincisi, teorem hiçbir alt sınır vermez: büyük $k$ için $2$ düğüm bölgesi olan özfonksiyonlar olabilir. Üçüncüsü, $U$ bağlantılı olmalıdır. İki ayrık eş diskte $\lambda_1 = \lambda_2$'dir ve bu değer için bir özfonksiyonun iki düğüm bölgesi olabilir.
:::

::: check chk:eei-nodal
1. Karenin $5$ özdeğeri için $u_t = \sin x \sin 2y + t \sin 2x \sin y$ olan $u_t$'nin, bütün gerçek $t$'ler için, $2$ düğüm bölgesi olduğunu gösterin.
2. $(0, \pi)^2$ üzerinde $\sin 2x \sin 2y$ fonksiyonunun $4$ düğüm bölgesi vardır. Ona hangi $k$ aittir?
3. $N$, $\lambda$ için bir özfonksiyonun bir düğüm bölgesi olsun. $\lambda_1(N) \le \lambda$ olduğunu gösterin. ($N$ pürüzsüzse, $u$'nun işareti ve @thm:eei-principal teoreminin 4. maddesi gereğince, eşitlik geçerlidir.)
4. @thm:eei-courant teoreminin ispatı iki ayrık disk için nerede bozulur?
:::
