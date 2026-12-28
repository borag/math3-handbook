---
title: "Kurallar"
source: content/F7-type-theory/09-inductive-constructions/02-cic-rules.md
source_hash: "2b2fb2e2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hesabın bir yargısının solunda iki parça vardır. $\Gamma$ bağlamı, Bölüm 7'deki gibi yerel değişkenleri tutar. Global ortam ise sabitleri, tipleriyle birlikte ve bir tanım söz konusuysa değeriyle birlikte tutar.

::: definition def:cic-environment (Global ortam) {lean="none: this library has only environments for a fragment with Nat built in, not inductive declarations"}
Bir **global ortam** (global environment) $\mathcal{E}$, her biri üç türden birine ait olan sonlu bir bildirim listesidir:

1. bir aksiyom $c : A$;
2. bir tanım $c : A := t$;
3. @def:indt-declaration içindeki gibi, bir $T$ tip oluşturucusunun kurucularıyla birlikte tümevarımsal bildirimi. Bu bildirim $T$ sabitini, her $c$ kurucusu için $T.c$ sabitini ve $T.\mathrm{rec}$ özyineleyicilerini ekler.

Bir ad en çok bir kez bildirilir ve her bildirim yalnızca kendinden önce bildirilen sabitleri kullanır. Her bildirim için kendinden önceki ortamda $A$ bir tip ve $t : A$ olduğunda, ayrıca her tümevarımsal bildirim orada @def:cic-inductive içindeki koşulları sağladığında ortam iyi biçimlidir.
:::

Bir ortamın sabitlerinin tipleri kapalıdır, bu yüzden bir sabit her bağlamda kullanılabilir. Bir $c : A := t$ tanımı, $c \to_\delta t$ δ-adımını verir.

::: definition def:cic-judgement (Kurallar) {lean="none: this library has only a fragment with simple types, not the sorts and the dependent types of the book"}
Sıralar, $u = 0, 1, 2, \dots$ için $\mathrm{Sort}\,u$ biçimindedir; burada $\mathrm{Prop} = \mathrm{Sort}\,0$ ve $\mathrm{Type}\,u = \mathrm{Sort}\,(u+1)$ olur. $\mathrm{imax}(u, 0) = 0$ ve $v > 0$ için $\mathrm{imax}(u, v) = \max(u, v)$ olsun. Terimler, sabitler eklenmiş hâliyle @def:dept-pts içindeki terimlerdir:
$$ t ::= x \mid c \mid \mathrm{Sort}\,u \mid \Pi x{:}t.t \mid \lambda x{:}t.t \mid t\,t. $$
$\mathcal{E}; \Gamma \vdash t : A$ yargısı şu kurallarla verilir:
$$ \dfrac{}{\mathcal{E}; \Gamma \vdash \mathrm{Sort}\,u : \mathrm{Sort}\,(u+1)}\ \mathrm{sort} \qquad \dfrac{x : A \in \Gamma}{\mathcal{E}; \Gamma \vdash x : A}\ \mathrm{var} \qquad \dfrac{(c : A) \in \mathcal{E}}{\mathcal{E}; \Gamma \vdash c : A}\ \mathrm{const} $$
$$ \begin{gathered} \dfrac{\mathcal{E}; \Gamma \vdash A : \mathrm{Sort}\,u \quad \mathcal{E}; \Gamma, x : A \vdash B : \mathrm{Sort}\,v}{\mathcal{E}; \Gamma \vdash \Pi x{:}A.B : \mathrm{Sort}\,(\mathrm{imax}(u, v))}\ \Pi \\[8pt] \dfrac{\mathcal{E}; \Gamma, x : A \vdash b : B \quad \mathcal{E}; \Gamma \vdash \Pi x{:}A.B : \mathrm{Sort}\,u}{\mathcal{E}; \Gamma \vdash \lambda x{:}A.b : \Pi x{:}A.B}\ \lambda \end{gathered} $$
$$ \dfrac{\mathcal{E}; \Gamma \vdash f : \Pi x{:}A.B \quad \mathcal{E}; \Gamma \vdash a : A}{\mathcal{E}; \Gamma \vdash f\,a : B[x := a]}\ \mathrm{app} \qquad \dfrac{\mathcal{E}; \Gamma \vdash t : A \quad \mathcal{E}; \Gamma \vdash B : \mathrm{Sort}\,u \quad A \equiv B}{\mathcal{E}; \Gamma \vdash t : B}\ \mathrm{conv} $$
Burada $\mathcal{E}$ iyi biçimlidir, $\Gamma$ $\mathcal{E}$ içinde iyi biçimli bir bağlamdır ve $(c : A) \in \mathcal{E}$, $\mathcal{E}$'nin $c$'yi $A$ tipiyle bildirdiği anlamına gelir. $\equiv$ çevrimi, terimler üzerinde şunları içeren en küçük kongrüanstır:

1. $(\lambda x{:}A.b)\,a \to_\beta b[x := a]$ β-adımları;
2. $\mathcal{E}$'nin her $c : A := t$ tanımı için $c \to_\delta t$ δ-adımları;
3. @def:indt-recursor içindeki gibi, $\mathcal{E}$'nin özyineleyicilerinin ι-adımları;
4. $x$, $f$ içinde serbest olmadığında $\lambda x{:}A.f\,x \equiv f$ η-denklemleri.
:::

Sıralar, Π, λ ve uygulama için kurallar, $\mathrm{Sort}\,u$ sıraları, $\mathrm{Sort}\,u : \mathrm{Sort}\,(u+1)$ aksiyomları ve $(u, v, \mathrm{imax}(u, v))$ kurallarıyla verilen saf tip sisteminin kurallarıdır. Π kuralının iki durumu vardır. $B$ bir önermeyse $v = 0$ olur ve $A$'nın sırası ne olursa olsun $\Pi x{:}A.B$ de bir önermedir: bu, `Prop`'un impredikatifliğidir ve yapılar hesabındaki $(\square, *)$ kuralıdır. Aksi hâlde düzey maksimumdur ve `Prop`'un üstündeki hiyerarşi predikatiftir: $\Pi x{:}\mathrm{Type}.\,x$ ifadesinin tipi $\mathrm{Type}$ değil, $\mathrm{Type}\,1$'dir. $\mathrm{Sort}\,u : \mathrm{Sort}\,u$ aksiyomu, Bölüm 10'da kurulan Girard paradoksunu verirdi.

Her ι-adımı, bir özyineleyicinin bir kurucu üzerindeki hesabıdır. $M$ motifi ile $z$ ve $s$ durumlarına sahip `Nat` özyineleyicisi için iki adım şudur:
$$ \mathrm{Nat.rec}\,M\,z\,s\,\mathrm{Nat.zero} \to_\iota z, \qquad \mathrm{Nat.rec}\,M\,z\,s\,(\mathrm{Nat.succ}\,n) \to_\iota s\,n\,(\mathrm{Nat.rec}\,M\,z\,s\,n). $$
η-denklemi Lean'de çevrimin bir parçasıdır ve $\lambda x{:}\mathrm{Nat}.\,\mathrm{Nat.succ}\,x$ terimini $\mathrm{Nat.succ}$'a eşit yapar. Ama $\to$ yeniden yazma bağıntısının bir adımı değildir: bu bölümde $\to$ bağıntısı, $\to_\beta$, $\to_\delta$ ve $\to_\iota$ bağıntılarının birleşimidir ve $\twoheadrightarrow$ onun yansıyan ve geçişken kapanışıdır. @fig:cic-conversion dördünü tek bir örnek üzerinde gösterir.

::: figure fig:cic-conversion {fig=f7-cic-conversion width=1.0}
Tek bir örnek üzerinde dört çevrim türü; `Nat.add`, @eq:cic-add içindeki add tanımıdır. η-denklemi `Nat.succ`'ı bir λ-terimine çevirir. Bir δ-adımı `Nat.add`'i açar, iki β-adımı argümanları yerine yerleştirir ve özyineleyici, $1 = \mathrm{Nat.succ}\,0$ üzerinde bir ι-adımı, iki β-adımı ve bir ι-adımıyla hesap yapar. Çekirdek aynı adımları yazdırır.
:::

Bu bölümde $\mathrm{add}$ şu tanımdır:
$$ \mathrm{add} : \mathrm{Nat} \to \mathrm{Nat} \to \mathrm{Nat} := \lambda (n\,m : \mathrm{Nat}).\,\mathrm{Nat.rec}\,(\lambda \_.\,\mathrm{Nat})\,n\,(\lambda (k\,\mathit{ih} : \mathrm{Nat}).\,\mathrm{Nat.succ}\,\mathit{ih})\,m, $$ {#eq:cic-add}
Bu tanım, Lean'in `Nat.add`'i gibi, ikinci argümanı üzerinde özyineleme yapar. Bir δ-adımı, iki β-adımı ve bir ι-adımı $\mathrm{add}\,n\,0 \twoheadrightarrow n$ sonucunu verir, bu yüzden $\mathrm{Eq}\,\mathrm{Nat}\,(\mathrm{add}\,n\,0)\,n \equiv \mathrm{Eq}\,\mathrm{Nat}\,n\,n$ olur. $\mathrm{add}\,0\,n$ terimi takılı kalır: özyineleyicisi $n$'nin bir kurucu olmasını bekler.

::: check chk:cic-rules
1. $\Pi A{:}\mathrm{Prop}.\,A$ hangi sıradadır, $\Pi A{:}\mathrm{Type}.\,A$ hangi sıradadır?
2. $\mathrm{add}\,2\,0$ terimini $2$'ye çeviren adımları yazın.
:::
