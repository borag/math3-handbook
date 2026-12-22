---
title: "Bağlantı: Lean'de tipli terimler"
source: content/F5-computability/05-lambda-calculus/08-lcalc-link-f4.md
source_hash: "e5922b97"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tipli λ-terimleri {#sec:lcalc-typed-link link=F4}

Bu kısım bölümü F4'ün [[typed-term|tipli terimlerine]] (@def:typ-typed-term) bağlar. `fun x => x + 1` gibi bir Lean terimi bir [[lambda-abstraction|lambda soyutlamasıdır]], yani $\lambda x.\, x + 1$ terimidir. Bu terimi `3`'e uygulamak ve hesaplamak bir β-adımıdır. Lean'in tanımsal eşitliği (@def:typ-definitional-equality) β-çevrimi de içerir, bu yüzden `rfl`, $(\lambda x.\, M) N = M[N/x]$ eşitliğini ispatlar.

Fark tiplerdedir. Her Lean teriminin bir tipi vardır. Bir fonksiyonun, hangi argümanları aldığını söyleyen bir $\alpha \to \beta$ [[function-type|fonksiyon tipi]] vardır. $\lambda x.\, x x$ teriminin tipi yoktur: $x \colon \alpha$ ise $x x$ için $x \colon \alpha \to \beta$ de gerekir ve hiçbir $\alpha$ tipi $\alpha \to \beta$ tipine eşit değildir. Basit tipli terimler her zaman normal biçime ulaşır. F7 bunu ispatlar. Bu yüzden her kısmi özyinelemeli fonksiyonu tanımlayamazlar.

Church sayıları bir tip taşır. $c_n$ sayısı bir $f \colon \alpha \to \alpha$ fonksiyonunu ve bir $x \colon \alpha$ başlangıcını alır, dolayısıyla tipi $(\alpha \to \alpha) \to \alpha \to \alpha$ olur. @eq:lcalc-arith içindeki $\mathsf{succ}$ ve $\mathsf{add}$ terimleri de tiplidir:

```lean
def Church (α : Type) := (α → α) → α → α

variable {α : Type}

def Church.add (m n : Church α) : Church α := fun f x => m f (n f x)

def two : Church α := fun f x => f (f x)
def three : Church α := fun f x => f (f (f x))
def five : Church α := fun f x => f (f (f (f (f x))))

example : Church.add (two : Church α) three = five := rfl
```

Çekirdek iki tarafı da $\lambda f x.\, f^5 x$ terimine indirger. Lean özyinelemeyi sabit noktalardan değil, özyineleyicilerden ve iyi temelli özyinelemeden alır. `partial` ile işaretlenmiş programları ispatların dışında tutar.

$\mathsf{mult}$ ile birlikte Church sayıları ve $m + n$'nin Church sayısının, $m$ ile $n$'nin Church sayılarının toplamı olduğunun ispatı @exr:lcalc-lean alıştırmasındadır.
