# Rastreio de Conserto

A loja cadastra o conserto e manda um link; o cliente acompanha, vê o orçamento e autoriza assinando.

- `public/index.html`: o site inteiro (só a pasta `public` vai para o ar).
- `email-confirmacao.html`: modelo do e-mail de cadastro (colar no Supabase, em Templates > Confirm signup).
- `email-redefinir-senha.html`: modelo do e-mail "esqueci minha senha" (colar no Supabase, em Authentication > Emails > Templates > Reset password).

Banco: projeto Supabase `rastreio-conserto` (ref `okezalbkitusnnwbuwpv`).

Nunca coloque aqui chaves secretas (Resend ou `service_role` do Supabase).
A chave `sb_publishable_...` do `index.html` é pública por natureza.
