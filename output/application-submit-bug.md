# Bug: "Submit application" — server error (Railway / aalabfst.org)

তারিখ: 2026-12-01
Status: **Fixed** (deploy বাকি)

## Symptom

Google দিয়ে নতুন member login করার পর `/account`-এ application form পূরণ করে
**Submit application** চাপলে পুরো page বদলে Next.js-এর global error page দেখায়:

```
This page couldn't load
A server error occurred. Reload to try again.
ERROR 355379721
```

এখানে `355379721` হলো exception-এর digest, error message নয়। আসল message server log-এ থাকে।

## Evidence (Railway production log)

```
prisma:error
Invalid `prisma.member.create()` invocation:

{
  data: {
    ...
    supervisor: { connect: { id: "cmuimkjc70010n527ymo0k0de" } },
    ...
    categoryId: "cmuimkjbv000wn527jwgrjgck",
    ~~~~~~~~~~
  }
}

Unknown argument `categoryId`. Did you mean `category`?
    at async ... (Next.js server chunk)
  digest: '1963444937'
```

একই error log buffer-এ ৮ বার (প্রতিবার আলাদা digest) — অর্থাৎ deterministic bug।

## Call path

```
MemberPortal (client) "Submit application"
  └─ src/actions/member-auth.ts :: submitApplication(profile)
       └─ src/lib/member-account.ts :: createPendingMember(user, values)
            ├─ toPrismaData(applicationFields, values, "create")
            └─ db.member.create({ ... })
```

Google-created user-এর কোনো `member` profile থাকে না, তাই `/account` পুরো
application form দেখায় এবং submit করলে এই path-এ যায়। (Google OAuth নিজে ঠিকই কাজ করছে।)

## Root cause

`toPrismaData()` supervisor বাছাই করা থাকলে relation object দেয়:
`supervisor: { connect: { id } }` — এটি Prisma-র **checked** create input।

কিন্তু `createPendingMember()`-এ হাতে লেখা ছিল scalar foreign key: `categoryId: ...` —
যা শুধু **unchecked** create input-এ valid।

Prisma একই `data` object-এ checked relation আর unchecked FK একসাথে নেয় না, তাই
পুরো `member.create` call-টাই `PrismaClientValidationError`-এ fail করে।
তাই supervisor সিলেক্ট করা applicant (Google user-রা portal-এ পুরো form পূরণ করে)
submit-এ error পায়; supervisor না দিলে call-টি unchecked input হিসেবে পাস হয়ে যায় —
এ কারণেই দেখে মনে হচ্ছিল "শুধু Google login-এর সমস্যা"। Email signup-এও supervisor
দিলে একই bug হতো, কারণ `createPendingMember()` দুই জায়গাতেই ব্যবহৃত হয়।

## Fix

`src/lib/member-account.ts` → `createPendingMember()`:

```diff
-      categoryId: category?.id ?? null,
+      // Must be the relation, not the `categoryId` scalar: when the applicant
+      // picked a supervisor, `data` already holds a relation object
+      // (`supervisor: { connect }`), and Prisma rejects mixing checked-input
+      // relations with unchecked-input foreign keys.
+      ...(category ? { category: { connect: { id: category.id } } } : {}),
```

এখন সব relation object, তাই checked input ব্যবহার হয়। category না মিললে key-টাই
যোগ হয় না (আগের `null` behaviour-এর সমতুল্য)। অন্য কোনো file/flow تغییر হয়নি।

## Verification

- লোকাল DB-তে production-এর হুবহু data shape দিয়ে আগের কোডে bug reproduce হয়েছে:
  `Unknown argument categoryId`।
- Fix-এর পর আসল `createPendingMember()` চালিয়ে: member তৈরি হয়, `supervisorId`,
  `categoryId`, `status: PENDING` ঠিক থাকে, `user.memberId` link হয়। টেস্ট row মুছে ফেলা হয়েছে।
- `npm run typecheck` পাস।

## Remaining

- Railway-তে নতুন deploy হলে fix live হবে।
- ভবিষ্যতে 같은 ধরনের bug এড়াতে: Prisma create/update data-তে FK scalar (`xxxId`) আর
  relation object (`xxx: { connect }`) একসাথে দেবেন না — যেকোনো একটি রূপ ব্যবহার করুন।
  `as never` cast থাকায় TypeScript এটি ধরতে পারেনি।
