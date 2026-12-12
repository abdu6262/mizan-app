# إعداد Supabase للتطبيق (`muhasabah_users`)

تم تضمين بيانات المشروع مسبقاً داخل `index.html`:
- URL: `https://nkxyajlejxobdgcvdfih.supabase.co`
- Key: `sb_publishable_k8brVM_uVzfcAIStKBjcig_Z8NGLO-o`

نفّذ الأمر التالي في **SQL Editor** داخل مشروعك على Supabase لإنشاء جدول الحسابات والمزامنة:

```sql
create table if not exists muhasabah_users (
  username_key text primary key,
  username text not null,
  email_key text,
  email text,
  password_hash text not null,
  gender text default 'male',
  payload jsonb not null,
  updated_at timestamptz default now()
);
create index if not exists idx_muhasabah_users_email_key on muhasabah_users (email_key);
alter table muhasabah_users enable row level security;
create policy "allow_all_for_app" on muhasabah_users for all using (true) with check (true);
```
