---
title: "Metateori"
source: content/F7-type-theory/09-inductive-constructions/05-cic-metatheory.md
source_hash: "3a04a2b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7'deki metateori hesaba aktarılır; sabitler ve özyineleyiciler için iki durum eklenir. Zor bir teorem olan normalleşme ise burada yalnızca ifade edilir.

::: theorem thm:cic-confluence (Konfluentlik) {lean="none: the proof of confluence for beta, delta and iota with eta on typed terms is long"}
1. β-adımlarının, δ-adımlarının ve ι-adımlarının $\to$ bağıntısı bütün terimler üzerinde konfluenttir. Dolayısıyla η olmayan çevrimde $A \equiv B$ ancak ve ancak $A$ ve $B$ ortak bir terime indirgenirse geçerlidir.
2. η-denklemiyle birlikte konfluentlik, @thm:cic-sn içindeki sistemin tipli terimleri üzerinde geçerlidir ve tipsiz terimler üzerinde geçersizdir [@werner1994].
:::

Madde 1'in fikri, Bölüm 1'deki Church ve Rosser ispatının paralel indirgemesidir. Adımlar hiçbir zaman çakışmaz: bir β-redeksin başında bir λ, bir δ-redeksin başında bir tanım, bir ι-redeksin başında ise ana öncülü bir kurucu olan bir özyineleyici vardır. Her sol tarafta her değişken bir kez bulunur. Böyle bir sistem aynı yöntemle konfluenttir. η-denklemi bunu tipsiz terimler üzerinde bozar. $\lambda x{:}A.\,(\lambda y{:}B.\,y)\,x$ terimi, λ'nın altındaki bir β-adımıyla $\lambda x{:}A.\,x$ olur, η ile ise $\lambda y{:}B.\,y$ olur. $A$ ve $B$ farklı normal tiplerse iki sonucun ortak bir indirgenmişi yoktur. Tipli bir terimde $A \equiv B$ olur ve Werner, normalleşmeden sonra tipli terimler için konfluentliği ispatlar.

Madde 1, Π-birebirliğini verir: η olmayan çevrimde $\Pi x{:}A.B \equiv \Pi x{:}A'.B'$ ise ikisi de aynı Π-tipine indirgenir, dolayısıyla $A \equiv A'$ ve $B \equiv B'$ olur. Ayrıca $\mathrm{Sort}\,u \equiv \mathrm{Sort}\,v$ ifadesinin yalnızca $u = v$ için geçerli olduğunu gösterir. @lem:dept-pts-basic içindeki yerine koyma lemması, üretim ve tiplerin tiplenmesi hesap için aynı ispatlarla geçerlidir. Burada β-eşitliği yerine $\equiv$ kullanılır ve sabitler kuralı için bir durum eklenir.

::: theorem thm:cic-subject-reduction (Özne indirgemesi) {lean="none: this library has only the case of a fragment with simple types and Nat, not the full calculus"}
$\mathcal{E}; \Gamma \vdash t : C$ ve $t \to t'$ ise $\mathcal{E}; \Gamma \vdash t' : C$ olur.
:::

::: proof
Teoremi, Π-birebirliğinin @thm:cic-confluence teoreminin 1. maddesinden geldiği η olmayan çevrim için ispatlarız. η ile birlikte Π-birebirliği gerekir ve 2. madde bunu yalnızca @thm:cic-sn içindeki sistem için verir. Türetim üzerinde tümevarımla, adımın $t$'nin bir parçasının içinde olduğu durumlar @thm:dept-subject-reduction içindeki gibi gider. Tümevarım hipotezi parçayı yeniden tipler ve kural aynı tiple ya da onunla çevrilebilir bir tiple uygulanır. Adımın kökte olduğu üç durum kalır.

β-adımı $(\lambda x{:}A.b)\,a \to_\beta b[x := a]$, @thm:dept-subject-reduction içindeki gibi gider. Üretim, $\Pi x{:}A'.B' \equiv \Pi x{:}A.B$ olacak biçimde $\Gamma, x : A' \vdash b : B'$ sonucunu ve $C \equiv B[x := a]$ olacak biçimde $\Gamma \vdash a : A$ sonucunu verir. Π-birebirliği $A \equiv A'$ ve $B \equiv B'$ sonucunu verir. Yerine koyma lemması $b[x := a] : B'[x := a]$ sonucunu verir ve bu tip $C$'ye çevrilebilir.

$\mathcal{E}$ içindeki bir $c : A := d$ tanımı için δ-adımı $c \to_\delta d$. Üretim $C \equiv A$ sonucunu verir. Ortam iyi biçimlidir, dolayısıyla $\mathcal{E}$'nin $c$'den önceki kısmında $d : A$ olur; zayıflatmayla bu, $\mathcal{E}$ içinde ve $\Gamma$ içinde de geçerlidir. Çevrim $d : C$ sonucunu verir.

ι-adımı $T.\mathrm{rec}\,\vec{p}\,M\,\vec{f}\,\vec{\imath}\,(c_j\,\vec{q}\,\vec{a}) \to_\iota f_j\,\vec{a}\,\vec{h}$. Uygulamalar üzerindeki üretim, parçaların tiplerini ve $C \equiv M\,\vec{\imath}\,(c_j\,\vec{q}\,\vec{a})$ sonucunu verir. Bu, @thm:indt-recursor-type içindeki durumdur; o teorem sağ tarafın tipinin $M\,\vec{e}\,(c_j\,\vec{p}\,\vec{a})$ olduğunu gösterir. Burada $\vec{e}$, $c_j$'nin verdiği indislerdir. Ana öncülün tipi $T\,\vec{q}\,\vec{e} \equiv T\,\vec{p}\,\vec{\imath}$ sonucunu verir. @thm:cic-confluence teoreminin 1. maddesi gereğince argümanlar çevrilebilirdir, dolayısıyla $\vec{q} \equiv \vec{p}$ ve $\vec{e} \equiv \vec{\imath}$ olur ve iki tip çevrilebilirdir.
:::

::: proposition prop:cic-unique-type (Tiplerin tekliği) {lean="none: uniqueness is proved in Lean only for a fragment with simple types, where conversion is equality, and the calculus with sorts and Π-types is not in Lean yet"}
$\mathcal{E}; \Gamma \vdash t : A$ ve $\mathcal{E}; \Gamma \vdash t : B$ ise $A \equiv B$ olur.
:::

::: proof
$t$ üzerinde tümevarımla ve üretimle. Bir $\mathrm{Sort}\,u$ sırasının tipleri $\mathrm{Sort}\,(u+1)$ ile çevrilebilirdir. Bir değişkenin tipi $\Gamma$'daki tipiyle, bir sabitin tipi $\mathcal{E}$'deki tipiyle çevrilebilirdir. $\Pi x{:}A_0.B_0$ için iki tip de $\mathrm{Sort}\,(\mathrm{imax}(u, v))$ biçimindeki sıralarla çevrilebilirdir. Burada $u$ ve $v$, $A_0$ ve $B_0$'ın sıralarının düzeyleridir. Tümevarım hipoteziyle bu sıralar çevrilebilirdir, dolayısıyla düzeyleri @thm:cic-confluence teoreminin 1. maddesi gereğince eşittir. $\lambda x{:}A_0.b$ için iki tip de, $b$'nin tipleri olan $B$ tipleri için $\Pi x{:}A_0.B$ ile çevrilebilirdir ve bunlar tümevarım hipoteziyle çevrilebilirdir. $f\,a$ için $f$'nin iki tipi de Π-tipleriyle çevrilebilirdir ve bu Π-tipleri tümevarım hipoteziyle birbirleriyle çevrilebilirdir. Π-birebirliği çevrilebilir $B$ ve $B'$ değer kümelerini verir, sonra $B[x := a] \equiv B'[x := a]$ olur.
:::

Bir sonraki teorem zor olanıdır. Yapılar hesabının güçlü normalleşmesi (@thm:dept-coc-sn), Bölüm 6'daki gibi indirgenebilirlik adaylarını kullanır. $\square$ içine giden özyineleyiciler tipleri özyinelemeyle tanımlar, dolayısıyla adaylar da özyinelemeyle tanımlanmalıdır. Werner bunu tezinde aşağıdaki sistem için yaptı.

::: theorem thm:cic-sn (Güçlü normalleşme, Werner'e göre) {lean="none: the proof of strong normalization for the calculus with inductive types is long"}
@def:dept-coc içindeki yapılar hesabını, @def:cic-inductive içindeki koşulları sağlayan $*$ içindeki tümevarımsal tiplerle ve bunların $*$ içine giden özyineleyicileriyle alın. Kurucuları $\square$ içinde bir tipte argüman almayan her tümevarımsal tip için $\square$ içine giden özyineleyiciler ekleyin. β, ι ve η çevrimiyle, tipi olan her terim $\to$ için güçlü normalleşendir [@werner1994].
:::

$\square$ içine giden özyineleyiciler güçlü elemedir. Teorem ne bu bölümdeki $\mathrm{Sort}\,u$ hiyerarşisini ne Coq teorisini ne de Lean teorisini kapsar. Lean için @prop:cic-abel-coquand gereğince teorem geçersizdir. Tanımlar hiçbir şey eklemez: her sabiti değeriyle değiştirin, son bildirimden ilkine doğru gidin. O zaman her δ-adımı kaybolur, diğer her adım en az bir adıma dönüşür ve art arda yalnızca sonlu sayıda δ-adımı vardır, çünkü her tanım yalnızca kendinden önceki sabitleri kullanır.

::: theorem thm:cic-decidable (Karar verilebilir tip denetimi) {lean="none: decidability is proved in Lean only for a fragment with simple types, which needs no normalization, and the case of the calculus, from strong normalization and confluence, is not in Lean yet"}
$\mathcal{E}$, @thm:cic-sn ve @thm:cic-confluence içindeki gibi, her tipli terimin güçlü normalleşen olduğu ve tipli terimlerin konfluent olduğu bir sistemin iyi biçimli bir ortamı olsun. O zaman bir $\Gamma$ bağlamı ve $t$ ile $A$ terimleri için $\mathcal{E}; \Gamma \vdash t : A$ olup olmadığı karar verilebilirdir ve bir bildirimin $\mathcal{E}$ içinde kabul edilebilir olup olmadığı karar verilebilirdir.
:::

::: proof
@thm:dept-decidable teoreminin 3. maddesinin ispatı aktarılır. $t$'nin bir tipini, kuralları aşağıdan yukarıya okuyarak çıkarın. Bir sıranın, bir değişkenin ya da bir sabitin kendi tipi vardır. Π için iki parçanın sıralarını çıkarın ve $\mathrm{imax}$ alın. λ için gövdenin tipini çıkarın. $f\,a$ için $f$'nin tipini bir $\Pi x{:}A'.B$ Π-tipine indirgeyin, $a$'nın tipini çıkarın, bunun $A'$ ile çevrilebilir olduğunu test edin ve $B[x := a]$ değerini döndürün. Her adım üretimin bir durumudur. Dolayısıyla $t$'nin bir tipi varsa algoritma bir tip bulur ve @prop:cic-unique-type gereğince çevrim farkıyla tek tiptir. Algoritma yalnızca tipli terimlerin tiplerini indirger ve bu tipler de tiplidir, dolayısıyla her indirgeme sona erer. İki tipli terim üzerindeki çevrim testi ikisini de normal biçimlere indirger ve onları η ve bağlı değişkenlerin adları farkıyla karşılaştırır. Konfluentlik gereğince bu, $\equiv$ bağıntısına karar verir. O zaman $\mathcal{E}; \Gamma \vdash t : A$ ancak ve ancak $A$'nın bir sırası varsa ve bulunan tip $A$ ile çevrilebilirse geçerlidir.

Bir bildirim için @def:cic-inductive içindeki 1, 2 ve 5. koşullar tip denetimleri ve düzey karşılaştırmalarıdır. 3 ve 4. koşullar kurucuların sözdizimi üzerindeki testlerdir ve Bölüm 8'deki program bunları çalıştırır.
:::

Sonraki kısmın çekirdeği tam normal biçimlere indirgemez. Zayıf baş normal biçimleri kullanır ve parçaları karşılaştırır. Bu daha hızlıdır ve tipli terimler üzerinde aynı cevapları verir. Bu çekirdeğin sıra hiyerarşisi @thm:cic-sn kapsamının dışındadır, dolayısıyla @rem:dept-sn-hypothesis içindeki gibi, sonlanması bir güçlü normalleşme hipotezine dayanır.
