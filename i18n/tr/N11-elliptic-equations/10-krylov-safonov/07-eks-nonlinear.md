---
title: "Tam doğrusal olmayan denklemler"
source: content/N11-elliptic-equations/10-krylov-safonov/07-eks-nonlinear.md
source_hash: "414fc2af"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ölçülebilir katsayılar neden önemlidir?

Hakkında yalnızca iki sınır bildiğimiz bir $A(x)$ matrisi nereden gelir? Çoğu zaman, verileri pürüzsüz olan doğrusal olmayan bir denklemden. O zaman $A$'yı yalnızca çözüm aracılığıyla biliriz ve çözüm hakkında henüz hiçbir şey bilmeyiz.

$\mathcal{S}$, simetrik $n \times n$ matrislerin uzayı ve $F \colon \mathcal{S} \to \mathbb{R}$ olsun. Şu denkleme
$$ F(D^2 u) = 0 $$ {#eq:eks-nonlinear}
$F$ afin değilse ve, en azından izin verilen matrislerin kümesi üzerinde, değişkenine pozitif bir matris eklendiğinde artıyorsa **tam doğrusal olmayan eliptik denklem** (fully nonlinear elliptic equation) denir. İkinci türevlerin kendileri doğrusal olmayan bir fonksiyonun içinde durur. Buna karşılık $-\Delta u = f(u)$ ve minimal yüzey denklemi ikinci türevlerde doğrusaldır. $F \in C^1(\mathcal{S})$ için $F_{ij} = \frac{\partial F}{\partial N_{ij}}$ yazarız; burada simetrik $H$ için $dF(N) H = \sum_{i,j} F_{ij}(N) H_{ij}$ ve $F_{ij} = F_{ji}$'dir. Şu koşul sağlanıyorsa $F$'ye, $a_0$ ve $a_1$ sınırlarıyla, *düzgün eliptik* deriz:
$$ a_0 |\xi|^2 \le \sum_{i,j} F_{ij}(N) \, \xi_i \xi_j \le a_1 |\xi|^2 \qquad \text{şunların hepsi için: } N \in \mathcal{S}, \ \xi \in \mathbb{R}^n . $$ {#eq:eks-f-elliptic}

::: example ex:eks-operators (Üç operatör)
1. *Kontrol.* Bir oyuncu, sonucu büyütmek için, her noktada özdeğerleri $a_0$ ile $a_1$ arasında olan $A_1, \dots, A_m$ simetrik matrislerinden birini seçer. Bu, $F(N) = \max_k A_k : N$ Bellman operatörüne götürür. Doğrusal fonksiyonların bir maksimumu olarak dışbükeydir.
2. *Uç durum.* Pucci operatörü, özdeğerleri $a_0$ ile $a_1$ arasında olan bütün simetrik matrisler üzerinden $A : N$'nin maksimumudur. $a_1$ çarpı $N$'nin pozitif özdeğerlerinin toplamı artı $a_0$ çarpı negatif özdeğerlerinin toplamıdır.
3. *Eğrilik.* $f > 0$ ile $\det D^2 u = f$ Monge-Ampère denklemi bir grafiğin eğriliğini belirler. Burada $F_{ij}$, $N_{ij}$'nin kofaktörüdür. $\det N > 0$ olan $N$'ler arasında yalnızca $N > 0$ için pozitif bir matristir. Demek ki denklem yalnızca dışbükey fonksiyonlar için eliptiktir ve $D^2 u$'nun bir sınırı olmadan @eq:eks-f-elliptic sağlanmaz.

İlk ikisi $C^1$ sınıfından değildir, çünkü iki matris aynı maksimumu verebilir. Aşağıdaki kestirim onlar için de geçerlidir. $H_+, H_- \ge 0$, $H = H_+ - H_-$ ve $H_+ H_- = 0$ olan parçalarıyla simetrik bir $H$ için $F(N + H) - F(N)$ sayısı $a_0 \operatorname{tr} H_+ - a_1 \operatorname{tr} H_-$ ile $a_1 \operatorname{tr} H_+ - a_0 \operatorname{tr} H_-$ arasındadır. Demek ki bu sayı, sınırları $a_0$ ve $a_1$ olan bir $A$ matrisi için $A : H$'dir ve bütün kullandığımız budur.
:::

*Farklar.* $u$ ve $v$, $C^2$ sınıfından ve $F(D^2 u) = F(D^2 v) = 0$ olsun. Analizin temel teoremi gereğince $w = u - v$ şunu sağlar:
$$ 0 = F(D^2 u) - F(D^2 v) = \sum_{i,j} a_{ij}(x) \, \partial_{ij} w , \qquad a_{ij}(x) = \int_0^1 F_{ij} \big( D^2 v + \tau (D^2 u - D^2 v) \big) \, d\tau . $$ {#eq:eks-difference}
$(a_{ij}(x))$ matrisinin sınırları $a_0$ ve $a_1$'dir. Burada süreklidir, ama süreklilik modülü, haklarında hiçbir kestirimimizin olmadığı $D^2 u$'ya ve $D^2 v$'ye bağlıdır. Demek ki @thm:eks-solvability ve Bölüm 6 düzgün sınırlar vermez, ama Krylov-Safonov teoremi verir. $v(x) = u(x + he)$ ile bu, tek bir çözüm hakkında bilgi verir.

::: proposition prop:eks-c1-estimate ($C^{1,\gamma}$'da kestirim)
$F \in C^1(\mathcal{S})$, @eq:eks-f-elliptic koşulunu sağlasın ve $u \in C^2(B_1)$, $B_1$'de $F(D^2 u) = 0$ ile sınırlı olsun. O zaman $\gamma \in (0, 1)$ ve $C$ evrensel sabitleriyle
$$ \sup_{B_{1/2}} |\nabla u| + \sup_{x \ne y \in B_{1/2}} \frac{|\nabla u(x) - \nabla u(y)|}{|x - y|^\gamma} \le C \, \sup_{B_1} |u| $$ {#eq:eks-c1-estimate}
olur.
:::

Üs, @thm:eks-holder teoremindekidir. İspat bu teoremi, @eq:eks-difference denklemini çözen $\frac1h (u(x + he) - u(x))$ fark bölümlerine uygular. Sonra $h \to 0$, $\nabla u$'nun Hölder normunu, $|\nabla u|$'nun daha büyük bir yuvar üzerindeki supremumuyla sınırlar. İnterpolasyon ve @lem:esc-absorb bu supremumu ortadan kaldırır. Adımlar @exr:eks-c1-proof alıştırmasıdır. $D^2 u$'nun sürekli olduğunu varsaydığımız halde sınır, $D^2 u$'nun büyüklüğünü içermez.

## İkinci türevler

Aynı hüner $\nabla u$ için yinelenip $D^2 u$'ya varılabilir mi? $F$ pürüzsüzse ve $u$'nun üç türevi varsa $w = \partial_k u$, $\sum F_{ij}(D^2 u) \, \partial_{ij} w = 0$'ı sağlar. Bu yine yalnızca $\nabla u$'nun bir kestirimini verir. $\partial_{kk} u$ için iki kez türev alınır:
$$ \sum_{i,j} F_{ij} \, \partial_{ij} (\partial_{kk} u) = - \sum_{i,j,r,s} F_{ij,rs} \, \partial_{ijk} u \, \partial_{rsk} u . $$ {#eq:eks-second}
Sağ taraf, hiçbir denetim altında olmayan üçüncü türevler içerir. Ama $F$ içbükeyse sağ taraf $\ge 0$'dır, $F$ dışbükeyse $\le 0$'dır. Demek ki her $\partial_{kk} u$ ve bir yöndeki her ikinci türev, sınırları $a_0$ ve $a_1$ olan bir denklemin bir alt çözümü ya da bir üst çözümüdür. @thm:eks-weak-harnack böyle fonksiyonlar için yapılmıştır.

Evans ve Krylov bunu 1982'de kullandı. Teoremleri şunu söyler: $F$, @eq:eks-f-elliptic sınırlarıyla dışbükey ya da içbükeyse bir $u \in C^2(B_1)$ çözümü şunu sağlar:
$$ \sup_{B_{1/2}} |D^2 u| + \sup_{x \ne y \in B_{1/2}} \frac{|D^2 u(x) - D^2 u(y)|}{|x - y|^\gamma} \le C \big( \sup_{B_1} |u| + |F(0)| \big) , $$ {#eq:eks-evans-krylov}
burada $\gamma$ ve $C$ yalnızca $n$, $a_0$ ve $a_1$'e bağlıdır [@evans1982; @krylov1983]. Bununla ve $F$'nin pürüzsüz yaklaşımlarıyla süreklilik yöntemi, Bellman denkleminin, bölgenin içinde $C^{2,\gamma}$ sınıfından olan çözümlerini verir. N32 bu teoremi ispatlar. Biz onu bu ciltte hiçbir yerde kullanmıyoruz.

Dışbükeylik olmadan yanıt boyuta bağlıdır. $n = 2$ için $D^2 u$'nun kestirimi, Nirenberg'in 1953'teki çalışmasının gösterdiği gibi, @eq:eks-f-elliptic koşulunu sağlayan bütün $F$'ler için doğrudur [@nirenberg1953b]. $n = 5$ için yanlıştır. Nadirashvili ve Vlăduţ her $\delta \in [0, 1)$ için, $5 \times 5$ matrisler üzerinde düzgün eliptik bir $F$ ve $F(D^2 u) = 0$'ın, $2 - \delta$ dereceden homojen ve $0$ dışında analitik olan bir çözümünü buldu [@nadirashvilivladut2013]. $\delta > 0$ için onun ikinci türevleri $0$'ın yakınında sınırsızdır. $u$'nun bağlı olmadığı ek değişkenler her $n \ge 5$ boyutunda örnekler verir. $n = 4$ için Aralık 2026 tarihli bir ön baskı, pürüzsüz bir $F$ için $\mathbb{R}^4$'te $0$'da iki kez türevlenebilir olmayan çözümler duyuruyor [@kim2026]. Henüz hakem değerlendirmesinden geçmemiştir. $n = 3$ için soru, bu satırların yazıldığı sırada bildiğimiz kadarıyla, hâlâ çözülmemiştir.

Böyle bir $u$, $C^2$ sınıfından değildir; öyleyse onun bir çözüm olması ne demektir? @eq:eks-nonlinear denkleminin bir test fonksiyonuna karşı integrali işe yaramaz. Fonksiyonlarla test edilir: pürüzsüz bir fonksiyon $u$'ya bir noktada yukarıdan değiyorsa $F$'nin onun Hesse matrisindeki değeri orada $\ge 0$ olmalıdır; aşağıdan değiyorsa $\le 0$ olmalıdır. Bu bir *viskozite çözümüdür* ve N17 bu kavramı inceler. @sec:eks-abp kısmının temas kümesinde bu fikir, pürüzsüz fonksiyonların yerinde düzlemlerle, zaten vardır.

::: check chk:eks-nonlinear
1. Bunların hangileri bütün $\mathcal{S}$ üzerinde düzgün eliptiktir: $F(N) = \operatorname{tr} N$, $F(N) = \operatorname{tr} N + \frac12 \sin(\operatorname{tr} N)$, $F(N) = \det N$?
2. Elemanları $3$ ve $-1$ olan köşegen matris için Pucci operatörünü $a_0 = 1$ ve $a_1 = 5$ ile hesaplayın.
3. $F$, @eq:eks-f-elliptic koşulunu sağlasın ve $u, v \in C^2(U) \cap C(\bar U)$, sınırlı bir $U$'da $\partial U$ üzerinde $u = v$ ile $F(D^2 u) = F(D^2 v)$'yi çözsün. $u = v$ olduğunu gösterin.
:::
