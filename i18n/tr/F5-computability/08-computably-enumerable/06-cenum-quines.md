---
title: Kendini yazdıran programlar
source: content/F5-computability/08-computably-enumerable/06-cenum-quines.md
source_hash: "45f26dca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir program kendi metnini yazdırabilir mi? İlk deneme, metni bir yazdırma komutunun içine yazmaktır. Ama o zaman metin yazdırma komutunu içerir, komut da yine metni içerir. Özyineleme teoremi bu sonsuz gerilemeyi keser.

::: proposition prop:cenum-quine (Kendi numarasını çıktı veren program)
Öyle bir $e$ vardır ki her $x$ için $\varphi_e(x) = e$ olur.
:::

::: proof
$P_b$ programı $(z, x)$ girdisinde $z$ çıktısını versin ve $f(z) = s^1_1(b, z)$ olsun. O zaman $\varphi_{f(z)}$ sabit $z$ fonksiyonudur ve $f$ tam ve hesaplanabilirdir. @thm:cenum-recursion gereğince $f$ fonksiyonunun bir sabit noktası $e$ vardır ve $\varphi_e = \varphi_{f(e)}$ sabit $e$ fonksiyonudur.
:::

::: lean prop:cenum-quine
:::

Hiçbir girdi almadan kendi metnini yazdıran programa **kendini yazdıran program** (quine) denir. Bu adı Hofstadter, filozof W. V. O. Quine'in anısına vermiştir [@hofstadter1979]. @prop:cenum-quine içindeki $P_e$ programı, metin yerine sayı kullanan, yazmaç programları için bir kendini yazdıran programdır. Onu yazdırmayız. Bölüm 1'deki Add programının numarası zaten $99$ basamaklıdır ve $P_e$, $e$ sayısını $R_0$ yazmacına birli düzende yazmak zorundadır. Bu da en az $e$ adım sürer.

Dizgileri olan bir dilde yapı kısadır. `examples/F5/ce` paketindeki `quine.go` dosyası @fig:cenum-quine içinde çizilmiştir. Dosyadaki `Quine` fonksiyonu @alg:cenum-quine algoritmasını izler. Dosyanın metnini bir şablon $s$ olarak tutar. Şablonun kendisinin yerinde bir `%q` boşluğu vardır. Fonksiyon `fmt.Sprintf(s, s)` değerini döndürür. Bu çağrı boşluğu, satır sonları, sekmeleri ve tırnakları kaçışlanmış biçimde, tırnak içindeki $s$ ile doldurur. Sonuç dosyanın kendisidir. `TestQuine` testi `quine.go` dosyasını diskten okur ve `Quine` çıktısıyla bayt bayt karşılaştırır.

::: algorithm alg:cenum-quine (Şablondan kendini yazdıran program)
1. programın metnini, $s$ değerini tutan dizginin yerinde bir boşlukla yazın ve bu metne $s$ deyin
2. programda $s$ değerini bu metne bir dizgi olarak eşitleyin
3. boşluğu, satır sonları, sekmeler ve tırnaklar kaçışlanmış biçimde tırnak içindeki $s$ ile doldurulmuş $s$ metnini çıktı olarak verin
:::

::: figure fig:cenum-quine {fig=f5-cenum-quine width=1.0}
Bir Go programı olarak kendini yazdıran program. Solda, `%q` boşluğuyla birlikte basıldığı hâliyle $s$ şablonu. Sağda, `Quine()` çıktısı. Boşlukta tırnak içinde $s$ vardır ve burada üç satıra bölünmüştür. Çıktı `quine.go` dosyasıdır.
:::

Bu program, özyineleme teoreminin ispatını izler. $s$ şablonu, bir metinle ne yapılacağını anlatan $P_v$ programıdır. Şablona kendi alıntısını veren `Sprintf(s, s)` çağrısı, $x$'i kendisine veren $d(x)$ dönüşümüdür. F2'deki köşegen lemması (@thm:inc-diagonal), $\psi(\ulcorner \sigma \urcorner)$ diyen bir $\sigma$ cümlesini aynı yolla kurar: boşluklu bir formülden ve ona yerine koyma yapan $\mathrm{diag}$ fonksiyonundan. Üç yapı tek bir fikirdir: kendine gönderme yapmanın maliyeti, bir alıntı ve bir yerine koymadan fazla değildir.

Bu fikrin mantık dışında da kullanımları vardır. Bilgisayar virüsü, kendi metnini başka dosyalara kopyalayan bir programdır ve özyineleme teoremi, bir programın kendi metnini veri olarak kullanabileceğini güvence altına alır. Thompson'ın derleyicisi klasik örnektir [@thompson1984]. Derleyici, oturum açma programını tanır ve ona bir arka kapı derler. Bir derleyicinin kaynağını da tanır ve arka kapısıyla birlikte kendisini yeni ikili dosyaya derler. Bir turdan sonra derleyicinin kaynağı temizdir ama ondan üretilen her derleyici hileyi taşımaya devam eder. “Kendini derle” adımı bir kendini yazdıran programdır (@exr:cenum-thompson1984).

::: check chk:cenum-quines
1. Bir program, bütün metnini içeren bir yazdırma komutuyla neden kendini yazdıramaz?
2. @prop:cenum-quine ispatında $P_{f(z)}$ programı girdisiyle ne yapar?
3. Go programının hangi kısmı $P_v$ rolünü, hangi kısmı $d$ rolünü oynar?
:::
