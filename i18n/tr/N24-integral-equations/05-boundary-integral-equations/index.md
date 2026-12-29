---
title: Laplace denklemi için sınır integral denklemleri
source: content/N24-integral-equations/05-boundary-integral-equations/index.md
source_hash: "11ac0ee0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir levhadaki sıcaklık zamana göre sabittir ve onu kenarda biliyoruz. İçerideki bir noktada sıcaklık kaçtır? İki boyutlu bir bölgede bir harmonik fonksiyon bulmak gerekir. Bu bölüm onu, bir boyutlu olan kenar üzerindeki bir fonksiyondan bulur. @fig:layr-ellipse, kenarında 32 nokta olan bir örneği gösteriyor.

::: figure fig:layr-ellipse {fig=n24-layr-ellipse width=0.8}
Kenarında 32 düğüm olan bir elips ve içeride $e^x \cos y$ harmonik fonksiyonunun düzey eğrileri. @sec:layr-opening kısmındaki program, fonksiyonun yalnızca 32 düğümdeki değerlerini bilir.
:::

Fikir eskidir. Bir eğri üzerindeki bir yük dağılımının bir potansiyeli vardır ve bu potansiyel, eğrinin üzerinde olmayan noktalarda harmoniktir. Bu yüzden kenarda doğru değerleri veren bir dağılım ararız. Bu koşul, eğri üzerinde bir integral denklemidir. Pürüzsüz bir eğri ve çift bir yük tabakası için denklemin çekirdeği süreklidir ve bir çözümün olup olmadığına Fredholm alternatifi karar verir. Böylece kenarda değerlerin verildiği problemi, içeride ve dışarıda, ve kenardan geçen akışın verildiği problemi çözeriz.

Bölümün ikinci yarısı bu denklemin $K$ operatörünü inceler. Eğri üzerinde bir birim yükün, içeride sabit bir potansiyel veren tam olarak bir dağılımı vardır. Bu dağılım bir sayı tanımlar: eğrinin logaritmik kapasitesi. $K$ operatörü simetrik değildir, ama ikinci bir iç çarpımla simetrik olur. Demek ki bütün özdeğerleri gerçektir ve Carl Neumann'ın klasik serisi yakınsar. Son kısım, $\mathbb{R}^3$'teki yüzeylere ve köşeleri olan eğrilere geçer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir harmonik fonksiyonu, kenar üzerindeki yoğunlukların iki potansiyelinin toplamı olarak yazmak;
- bir çift tabaka potansiyelinin ve bir tek tabaka potansiyelinin, eğrinin iki tarafından limitlerini hesaplamak;
- Dirichlet problemini ve Neumann problemini, içeride ve dışarıda, ikinci tür denklemlere dönüştürmek ve bunların ne zaman bir çözümü olduğunu söylemek;
- böyle bir denklemi çözen kısa bir program yazmak ve cevabının nerede iyi olduğunu bilmek;
- bir diskin ve bir elipsin denge yoğunluğunu ve logaritmik kapasitesini bulmak;
- $K$'nin özdeğerlerinin gerçek olduğunu ispatlamak, onları bir elips için hesaplamak ve Dirichlet problemini yakınsak bir seriyle çözmek;
- $\mathbb{R}^3$'teki bir yüzeyde hangi adımların değiştiğini ve bir köşede neyin bozulduğunu söylemek.

## Ön koşullar

Ana araç, zayıf tekilliği olan çekirdekler için Fredholm alternatifidir (@thm:fdet-weak-compact, @thm:fdet-alternative). N2'den Green teoreminin akı biçimi (@prop:green-flux-form), Jordan eğri teoremi (@thm:jordan-curve) ve ters fonksiyon teoremi (@thm:inverse-function) gerekir. N5'ten ortalama değer teoremi, maksimum ilkesi ve Dirichlet probleminde teklik (@thm:harm-mean-value, @thm:harm-maximum, @cor:harm-uniqueness) gerekir.

@sec:layr-neumann-poincare, kompakt bir operatörün spektrumunu ve Gelfand formülünü kullanır (@thm:fred-spectrum, @thm:sptr-gelfand). @sec:layr-surfaces, Fredholm operatörlerini, kapalı fonksiyon teoremini ve Arzelà-Ascoli teoremini kullanır (@def:fred-operator, @prop:fred-ideal, @thm:implicit-function, @thm:asc-arzela-ascoli). N6'dan monoton ve baskın yakınsaklık, parametreli integraller, kutupsal koordinatlar ve değişken değiştirme (@thm:mct-monotone, @thm:mct-dominated, @thm:mct-parameter-derivative, @thm:cvar-polar, @thm:cvar-change-of-variables) gerekir.

Metin “gerçek” demiyorsa fonksiyonların değerleri karmaşıktır. @thm:harm-maximum gerçek fonksiyonlar üzerinedir ve onu gerçek kısım ile sanal kısım için kullanırız. Bir açık küme üzerinde harmonik denen bir fonksiyonun orada bütün mertebelerden sürekli türevleri vardır. $\nabla$ sembolü gradyandır; bir nokta, karmaşık eşlenik almayan iç çarpımdır.
