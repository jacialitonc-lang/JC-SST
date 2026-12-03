# JC SST — Flutter

Aplicativo Android de apoio a profissionais de Segurança do Trabalho.

## Recursos iniciais
- Cadastro local do profissional (nome e área).
- Módulos de APR, checklists, inspeções, fichas de EPI, relatórios, treinamentos e planos de ação.
- Registros armazenados localmente em SQLite.
- Uso offline após a instalação.

## Gerar APK
O GitHub Actions compila o APK quando houver push na branch `main` ou quando o workflow for executado manualmente.

No GitHub: **Actions → Gerar APK JC SST → Run workflow**.
Ao terminar, abra a execução e baixe o artefato `jc-sst-apk`.

## Importante
Esta é uma primeira versão funcional de estrutura/MVP. Os formulários são registros genéricos e ainda precisam ser ampliados e validados tecnicamente antes do uso operacional. O app não substitui documentos legalmente exigidos nem assinatura de profissional legalmente habilitado.
