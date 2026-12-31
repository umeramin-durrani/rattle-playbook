# Before and after

Three product sentences and what happens when you try to write each one as a contract. The interesting part is the last line of each, where the contract stops and the rest of the system begins.

**These are sketches. They have no function body and nothing is proved.** The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md).

---

## 1. Refunds

**The spec says:** "A customer can get a refund, but never more than they paid."

**Rules you can test**

- One refund can be part of the payment.
- All refunds together never pass the payment.
- A refused refund changes nothing.

**The sketch**

```rattle
#[derive(Drop)]
#[total]
pub struct Charge {
    captured: u32,
    refunded: u32,
    ghost within: { refunded ≤ captured },
}

impl Charge {
    #[total]
    pub fn refund(&mut self, amount: u32) -> bool
        ensures accepted { result ≡ true → self.new.refunded ≡ self.old.refunded + amount }
        ensures refused { result ≡ false → self.old.captured < self.old.refunded + amount × self.new.refunded ≡ self.old.refunded }
        ensures same_charge { self.new.captured ≡ self.old.captured }
    {
        // body not written
    }
}
```

**What it leaves open:** the card may still be charged twice, because that happens outside this code. [Full template](../contracts/payments-and-refunds.md).

---

## 2. Booking

**The spec says:** "Guests can reserve a room only if it is free for every night of the stay."

**Rules you can test**

- Check in is before check out.
- A new stay does not overlap a confirmed one.
- A refused booking changes nothing.

**The sketch**

```rattle
#[derive(Drop)]
pub struct Booking {
    start: u32,
    end: u32,
}

pub fn book(calendar: &mut Vec<Booking>, wanted: Booking) -> bool
    requires { wanted.start < wanted.end }
    ensures accepted { result ≡ true → (specs.IsFree calendar.old wanted × calendar.new ≡ calendar.old ++ [ wanted ]) }
    ensures refused { result ≡ false → ((specs.IsFree calendar.old wanted → ⊥) × calendar.new ≡ calendar.old) }
{
    // body not written
}
```

`IsFree` is a word the author has to define. [The full template](../contracts/booking-no-double-book.md) shows how.

**What it leaves open:** an admin screen that writes to the calendar without calling this function.

---

## 3. Agent spending

**The spec says:** "The agent can buy from approved tools up to its cap, and asks a human before anything it cannot undo."

**Rules you can test**

- The tool is on the list.
- Total spend stays within the cap.
- An irreversible action has a human yes.

**The sketch**

```rattle
#[derive(Drop)]
pub struct Budget {
    cap: u32,
    spent: u32,
    ghost within: { spent ≤ cap },
}

pub fn approve(
    budget: &mut Budget,
    allowed_tools: &[u32],
    tool: u32,
    cost: u32,
    is_irreversible: bool,
    human_said_yes: bool,
) -> bool
    ensures approved { result ≡ true → (budget.new.spent ≡ budget.old.spent + cost × specs.IsListed tool allowed_tools.now) }
    ensures confirmed { result ≡ true → is_irreversible ≡ true → human_said_yes ≡ true }
    ensures refused { result ≡ false → budget.new.spent ≡ budget.old.spent }
    ensures reason { result ≡ false → (budget.old.cap < budget.old.spent + cost ⊎ (specs.IsListed tool allowed_tools.now → ⊥) ⊎ (is_irreversible ≡ true × human_said_yes ≡ false)) }
    ensures same_cap { budget.new.cap ≡ budget.old.cap }
{
    // body not written
}
```

**What it leaves open:** any path to a tool that does not pass through `approve`. [Full template](../contracts/ai-agent-guardrails.md).

---

## What changes when you do this

A spec can hide behind words like "should" and "properly". A condition cannot. Some rules will not fit into `requires` and `ensures` at all, such as "the customer gets an email within five minutes". That does not make them bad rules. It means they need monitoring, not a proof.

To try your own sentence, use the [spec to contract skill](../agent-skills/spec-to-contract/SKILL.md) or the [guide for PMs](../for-pms/spec-to-contract.md).
