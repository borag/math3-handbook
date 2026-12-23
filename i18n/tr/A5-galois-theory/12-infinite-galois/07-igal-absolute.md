---
title: Mutlak Galois grubu
source: content/A5-galois-theory/12-infinite-galois/07-igal-absolute.md
source_hash: "64347417"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$K$ cisminin her Galois genişlemesi, tek bir en büyük Galois genişlemesinin içinde yer alır. Bu genişlemenin grubu, bu kitaptaki bütün Galois gruplarını bölüm grupları olarak bir arada toplar. Bu kısım ona ad verir, hesaplamanın mümkün olduğu cisimler için onu hesaplar ve $\mathbb{Q}$ üzerinde onu inceleyen kitaplara işaret eder.

## En büyük Galois genişlemesi

$\overline{K}$, $K$'nin bir cebirsel kapanışı olsun. $\mathbb{F}_p$ için bir tane @sec:igal-closure-fp kısmında kurduk. $\mathbb{Q}$ için $\mathbb{C}$ içindeki cebirsel sayılar cismi $\overline{\mathbb{Q}}$ bir cebirsel kapanıştır (@ex:fext-algebraic-numbers). Her $K$ cisminin bir cebirsel kapanışı vardır (@thm:aclo-existence) ve herhangi iki cebirsel kapanış $K$ üzerinde izomorftur (@thm:aclo-uniqueness).

$\overline{K}$ içinde $K$ üzerinde ayrılabilir olan elemanlar, ayrılabilir kapanış denen bir $K^{\mathrm{sep}}$ alt cismini oluşturur (@cor:sepn-separable-tower sonucunun 3. maddesi). Ayrılabilir bir elemanın eşlenikleri ayrılabilir olduğundan, bu cisim $K$ üzerinde normaldir. Dolayısıyla $K^{\mathrm{sep}}/K$ Galois'dır. $K$ mükemmel olduğunda, örneğin karakteristiği 0 olduğunda ya da sonlu bir cisim olduğunda, $K^{\mathrm{sep}} = \overline{K}$ olur.

$K$'nin **mutlak Galois grubu** (absolute Galois group), Krull topolojisiyle birlikte $G_K = \operatorname{Gal}(K^{\mathrm{sep}}/K)$ grubudur. $K$'nin her sonlu Galois genişlemesi $E$, $K$ üzerinde $K^{\mathrm{sep}}$ içine gömülür. O zaman $\operatorname{Gal}(E/K)$, $G_K$'nin $\operatorname{Gal}(K^{\mathrm{sep}}/E)$ açık normal alt grubuna göre bölüm grubudur. Bu, $K^{\mathrm{sep}}$ sayılabilir olduğunda (örneğin $\mathbb{Q}$ ve $\mathbb{F}_q$ için) @thm:igal-fundamental teoreminin 4. maddesinden çıkar. $K^{\mathrm{sep}}$ sayılamaz olduğunda da @prop:igal-extend önermesi, ondan sonraki açıklamada belirtildiği gibi Zorn lemmasıyla ispatlanınca aynı sonuç geçerlidir. Böylece $K$ üzerindeki sonlu Galois grupları, tam olarak $G_K$'nin açık normal alt gruplara göre sonlu bölüm gruplarıdır.

## Dört cisim

Sonlu bir cisim için cevap @thm:igal-galois-fp teoremidir. İspatı $p$ yerine $q$ ile de işler, dolayısıyla $G_{\mathbb{F}_q} \cong \widehat{\mathbb{Z}}$ olur ve bu grup $x \mapsto x^q$ ile topolojik olarak üretilir.

$\mathbb{R}$ için, $\mathbb{C}$ cismi @thm:ftgt-fta gereğince cebirsel kapalıdır ve $\mathbb{R}$ üzerinde cebirseldir. Bu yüzden $\overline{\mathbb{R}} = \mathbb{C}$ ve $G_{\mathbb{R}} = \operatorname{Gal}(\mathbb{C}/\mathbb{R}) \cong \mathbb{Z}/2$ olur. Bu grubu karmaşık eşlenik alma üretir. $\mathbb{C}$ için ise $G_{\mathbb{C}}$ aşikârdır.

$\mathbb{Q}$ için $G_{\mathbb{Q}} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$ grubunun tam bir betimlemesi bilinmemektedir. $\overline{\mathbb{Q}}$ cismi sayılabilirdir, bu yüzden @thm:igal-fundamental ona uygulanır. Bu bölümdeki her Galois genişlemesi, $G_{\mathbb{Q}}$'nun bir bölüm grubunu verir:

- $\operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q}) \cong \widehat{\mathbb{Z}}^\times$, @thm:igal-cyclotomic gereğince;
- $\operatorname{Gal}(\mathbb{Q}(\zeta_{p^\infty})/\mathbb{Q}) \cong \mathbb{Z}_p^\times$, birincinin bir bölüm grubu;
- @prop:igal-square-roots önermesindeki $(\mathbb{Z}/2)^{\mathbb{N}}$ grubu, o da birincinin bir bölüm grubudur, çünkü $\sqrt p \in \mathbb{Q}^{\mathrm{ab}}$.

$G_{\mathbb{Q}}$'nun komütatör alt grubunun kapanışı, Kronecker-Weber teoremi gereğince $\operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q}^{\mathrm{ab}})$ olur. Dolayısıyla $G_{\mathbb{Q}}$'nun kapalı bir normal alt gruba göre en büyük değişmeli bölüm grubu $\widehat{\mathbb{Z}}^\times$'tir. Değişmeli olmayan bölüm grupları işin zor kısmıdır. Ters Galois problemi, her sonlu grubun $G_{\mathbb{Q}}$'nun bir bölüm grubu olup olmadığını, yani $\mathbb{Q}$'nun bir sonlu genişlemesinin Galois grubu olup olmadığını sorar. Shafarevich bunu çözülebilir gruplar için ispatladı. Birçok basit grup için bilinmektedir, genel durumda ise hâlâ çözülmemiştir.

## Mutlak Galois grubu nereye gider

T2 Cebirsel Sayı Teorisi, $G_{\mathbb{Q}}$'yu sonlu bölüm grupları aracılığıyla inceler. Sonlu bir Galois genişlemesi $E$ içinde dallanmayan bir $p$ asalının, $\operatorname{Gal}(E/\mathbb{Q})$ içinde bir Frobenius elemanı vardır. Bu, $p$ modülünde indirgendiğinde $x \mapsto x^p$ olan bir eşlenik sınıfıdır. Chebotarev teoremi her sınıfın ne sıklıkla ortaya çıktığını söyler ve Bölüm 10 Galois gruplarını tahmin etmek için bu teoremi kullandı. Sınıf cisimleri teorisi, Kronecker-Weber'in $\mathbb{Q}$ için yaptığı gibi, her sayı cismi $K$ için $G_K$'nin değişmeli bölüm grubunu betimler. T4 Eliptik Eğriler, $G_{\mathbb{Q}}$'yu bir eliptik eğrinin $\ell^k$ mertebeli noktaları üzerinde etki ettirir. Bu noktalar $(\mathbb{Z}/\ell^k)^2$ grubunu oluşturur ve $k$ üzerinden ters limit, Tate modülü $\mathbb{Z}_\ell^2$'dir. Böylece etki, Krull topolojisine göre sürekli olan bir $G_{\mathbb{Q}} \to \operatorname{GL}_2(\mathbb{Z}_\ell)$ homomorfizmasıdır. @sec:igal-cyclotomic kısmındaki siklotomik karakter, birim kökler için aynı kurulumdur ve $\operatorname{GL}_1(\mathbb{Z}_\ell) = \mathbb{Z}_\ell^\times$ olur.

::: check chk:igal-absolute
1. $G_{\mathbb{F}_9}$ nedir ve onu hangi eleman topolojik olarak üretir?
2. $\operatorname{Gal}(\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q})$ neden $G_{\mathbb{Q}}$'nun bir bölüm grubudur? Açık normal alt grubu söyleyin.
3. $G_{\mathbb{R}}$'nin açık alt grupları nelerdir ve hangi cisimleri sabit bırakırlar?
:::
