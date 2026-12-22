---
title: "İfadeler ve ortam"
source: content/F7-type-theory/12-lean-kernel/02-lkern-expressions.md
source_hash: "8ea15c11"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çekirdek terimleri tek bir biçimde, `Lean.Expr` tipinde okur ve bir ortam sabitlere anlamlarını verir.

## Çekirdek ifadeleri

::: definition def:lkern-expression (Çekirdek ifadesi)
Lean 4'ün **çekirdek ifadesi** (kernel expression), `Lean.Expr` tipinin bir değeridir ve on iki kurucuyla oluşturulur:

1. `bvar i`, de Bruijn indisi $i$ olan bağlı değişken;
2. `fvar x`, yerel bağlamdaki bir hipotezin yerine geçen serbest değişken;
3. `mvar m`, bir metadeğişken, yani ayrıntılandırıcının hâlâ doldurması gereken bir boşluk;
4. `sort u`, bir $u$ düzeyi için $\mathrm{Sort}\,u$ sırası;
5. `const c us`, adı $c$ olan ve düzey listesi $us$ olan sabit;
6. `app f a`, $f$'nin $a$'ya uygulanması;
7. `lam x A b bi`, bağlayıcı adı $x$ ve bağlayıcı bilgisi $bi$ olan $\lambda x{:}A.\,b$ λ-terimi;
8. `forallE x A B bi`, $\Pi x{:}A.\,B$ Π-tipi;
9. `letE x A v b nd`, $\mathrm{let}\ x : A := v;\ b$ yerel tanımı;
10. `lit l`, bir literal: bir doğal sayı `natVal n` ya da bir dizgi `strVal s`;
11. `mdata d e`, $d$ üstverisini taşıyan $e$ ifadesi;
12. `proj S i e`, $S$ yapısının bir terimi olan $e$'nin 0'dan başlayarak sayılan $i$ numaralı alanı.

Bir düzey `zero`, `succ u`, `max u v`, `imax u v`, bir parametre `param p` ya da bir düzey metadeğişkenidir.
:::

::: lean def:lkern-expression
:::

`lam` ve `forallE` ifadelerinin bağlayıcı bilgisi, yani argümanın açık, örtük ya da örnek olduğunu söyleyen bilgi, ayrıntılandırıcı içindir. Çekirdek bunu yok sayar. `letE` içindeki `nd` bayrağını ve `mdata` içindeki üstveriyi de yok sayar.

Çekirdek hiçbir metadeğişkeni kabul etmez. Bir bildirimi denetlemeden önce tipin ve değerin `mvar` ya da `fvar` içermediğini test eder, aksi hâlde bildirimi reddeder. Serbest değişkenler yalnızca denetleyicinin içinde görünür. Denetleyici $\lambda x{:}A.\,b$ ifadesinin bağlayıcısının altına girerken $b$ içindeki `bvar 0` yerine tipi $A$ olan yeni bir `fvar` koyar. Bu, Bölüm 1'deki yerel olarak adsız yöntemdir: bağlı değişkenler sayıdır (@def:ulc-de-bruijn), serbest değişkenlerin ise adı vardır, bu yüzden hiçbir yakalama olamaz. `lam x A b bi` içindeki $x$ adı yalnızca yazdırmak için saklanır.

`fun (f : N → N) (x : N) => f (f x)`, küçük bir dosyadaki `twice` tanımının değeridir ve @sec:lkern-print-axioms kısmı bu dosyayı dışa aktarır. Bu değerde her `f`, `bvar 1` ve `x`, `bvar 0` olur, çünkü bir de Bruijn indisi, bir değişkenle kendi bağlayıcısı arasındaki bağlayıcıları sayar. @fig:lkern-expr ile gösterilen ağaç, `lkern -tree twice` komutunun yazdırdığı ağaçtır. `N → N` oku, gövdesi kendi değişkenini kullanmayan bir Π-tipidir ve bağlayıcı adını ayrıntılandırıcı uydurmuştur.

::: figure fig:lkern-expr {fig=f7-lkern-expr width=1.0}
`fun (f : N → N) (x : N) => f (f x)` ifadesinin çekirdek ifadesi, bir ağaç olarak. Her düğüm `Lean.Expr`'in bir kurucusudur. `f`'nin `N → N` tipi bir `forallE` düğümüdür. Her bağlı değişken, altında adı yazılı olan bağlayıcısının renginde çizilir.
:::

Ayrıntılandırıcı, gösterimi, tip sınıflarını ve her sabitin düzeylerini açıkça yazar. Kaynaktaki her sayı terimi, `OfNat.ofNat` ifadesinin bir literale uygulanması olur (@exr:lkern-expr-succ).

## Ortam

::: definition def:lkern-environment (Lean'in ortamı)
Çekirdeğin [[typing-environment|ortamı]], adları sabitlere eşler. Her sabitin bir adı, bir düzey parametreleri listesi ve bir tipi vardır ve sekiz türden birindendir:

1. değeri olmayan bir aksiyom;
2. değeri ve bir indirgeme ipucu olan bir tanım: `opaque`, `abbrev` ya da $h$ yüksekliğiyle `regular h`;
3. değeri olan bir teorem;
4. çekirdeğin hiçbir zaman açmadığı bir değere sahip opak bir sabit;
5. bölüm tiplerinin dört sabitinden biri (@def:lkern-quot);
6. parametreleri, indisleri ve kurucuları olan bir tümevarımsal tip;
7. tümevarımsal tipi ve alan sayısı olan bir kurucu;
8. hesaplama kuralları olan bir özyineleyici.

Bir bildirim yalnızca ortamda zaten bulunan sabitleri kullanabilir. Karşılıklı bir tümevarımsal bloğun tipleri ve kurucuları bunun dışındadır. Bir ad da yalnızca bir kez bildirilir.
:::

::: lean def:lkern-environment
:::

Bu, @def:cic-environment içindeki global ortamdır, yalnızca daha fazla türü vardır. Çekirdek bir teoremin tipinin bir önerme olduğunu denetler ve teoremi `opaque` ipucuna sahipmiş gibi ele alır, bu yüzden @sec:lkern-checking kısmındaki denetim onu en son açar. Opak bir sabit bir tanım gibi denetlenir ama ortama bilinen bir tanığı olan bir aksiyom gibi girer, bu yüzden değeri hiçbir zaman açılmaz.

Çekirdek ipuçlarına güvenmez: bir ipucu yalnızca @sec:lkern-checking kısmındaki açma sırasını belirler ve Lean'in kaynağı ipuçlarının “yalnızca başarımı etkilediğini” söyler. Ayrıntılandırıcı bir tanıma, değerindeki en büyük `regular` tanım yüksekliğinden bir fazla yükseklik verir. Bu yüzden yukarıdaki küçük dosyada `twice` yüksekliği 1'dir ve `two := twice s z` yüksekliği 2'dir.

::: check chk:lkern-expressions
1. `fun (a b : Prop) => a` ifadesinin çekirdek ifadesini de Bruijn indisleriyle yazın.
2. Bir taktik, bir ispat terimi içinde bir metadeğişken bırakıyor. Çekirdek bildirime ne yapar?
:::
