# Nexus Compliance Platform

## Overview
The Nexus Compliance Platform is a multi-tenant system designed for efficient querying of judicial processes via the Bigdatacorp API. Its core purpose is to significantly reduce operational costs (up to 60%) through intelligent caching, ensure robust data security using Row Level Security (RLS), and automate legal risk analysis for approving leads and resellers. The platform aims to provide a streamlined, secure, and cost-effective solution for compliance checks.

## User Preferences
I want iterative development, with explanations provided in a simple language. Before making any major changes, ask me for confirmation.

## System Architecture

### UI/UX Decisions
The frontend is built with React 18, TypeScript, Vite, TailwindCSS, and shadcn/ui, focusing on a modern, responsive user experience with reusable components for Dashboard and History pages.

### Technical Implementations
- **Frontend**: React 18 + TypeScript + Vite + TailwindCSS + shadcn/ui.
- **Backend**: Node.js + Express + TypeScript.
- **Database**: PostgreSQL (Neon/Supabase MESTRE) managed with Drizzle ORM, chosen for its production-readiness, auto-scaling, RLS, and monitoring capabilities in a multi-tenant environment.
- **Deployment**: Replit Autoscale for cost-effective, stateless deployment.
- **Data Protection**: CPF data is never stored in plain text. SHA-256 hashing is used for cache lookups, and AES-256 encryption is applied for CPF data during auditing. RLS is implemented for strict tenant isolation.
- **Global Multi-Tenant Cache System**: Designed for maximum cost savings (up to 100% with global reuse), global cache lookups across all tenants, complete auditability via `origin_check_id` and `created_by` tracking, strict tenant isolation in dashboards, and race condition handling for concurrent CPF queries. Strict validation rejects requests without `tenantId`/`userId` when Supabase Master is active, and RLS compliance is maintained.
- **Risk Analysis Algorithm**: Automatically calculates a risk score (0.00 - 10.00) based on judicial factors, leading to automated classification (approved, rejected, manual_review).
- **Bigdatacorp Client**: Features retry mechanisms and rate limiting (2 requests/second) for reliable API interaction.
- **Forms Automation**: Integrates with client Supabase `form_submissions` table to automatically process approved submissions. Extracts CPFs, performs compliance checks via Bigdatacorp, and tracks status in `form_submissions_compliance_tracking`.

### Feature Specifications
- **API Endpoints**: Provides endpoints for compliance checks, aggregated statistics, historical queries, health checks, and forms automation.
- **Database Schema**: Key tables include `tenants_registry` for multi-tenant management, `datacorp_checks` for cached CPF queries, `compliance_audit_log` for tracking user actions, and `form_submissions_compliance_tracking` for automation.
- **Automated Classification Rules**: Defines clear rules for assigning statuses based on risk scores and specific legal criteria.
- **Authentication**: Implemented real authentication using Supabase Auth, with user and tenant management, replacing hardcoded demo values. Includes a login page and protected routes, with a graceful fallback to a demo mode for development environments.

## External Dependencies
- **Bigdatacorp API**: For querying judicial processes.
- **PostgreSQL (Neon/Supabase)**: The primary database solution, with Supabase MESTRE specifically for production multi-tenant environments.
- **Drizzle ORM**: For object-relational mapping with PostgreSQL.

## Recent Changes

### November 16, 2025 - Replit Environment Setup Complete ✅
**Objective**: Successfully imported and configured the project in the Replit environment.

**Actions Completed**:
1. ✅ Installed all npm dependencies (524 packages)
2. ✅ Created PostgreSQL database and pushed schema using Drizzle ORM
3. ✅ Configured development workflow to run on port 5000
4. ✅ Verified frontend and backend are running correctly
5. ✅ Configured deployment for Replit Autoscale (production ready)
6. ✅ Application running in demo mode (works without external APIs)

**Current Status**:
- 🟢 **Server**: Running on port 5000
- 🟢 **Database**: PostgreSQL provisioned with complete schema
- 🟢 **Frontend**: React + Vite serving correctly with hot reload
- 🟢 **Backend**: Express API serving on port 5000
- 🟡 **Demo Mode**: Active (Supabase integrations not configured)
- 🟢 **Deployment**: Configured for Replit Autoscale

**Optional Integrations** (for production use):
To enable full functionality, you can configure these optional API keys:
- **Bigdatacorp API**: `BIGDATACORP_TOKEN` - For querying judicial processes
- **Supabase Master**: `SUPABASE_MASTER_URL`, `SUPABASE_MASTER_KEY` - For global cache across tenants
- **Client Supabase**: `REACT_APP_SUPABASE_URL`, `REACT_APP_SUPABASE_ANON_KEY` - For authentication
- **Encryption**: `ENCRYPTION_KEY` - For CPF data encryption (32 characters)

**Next Steps**:
1. The application is fully functional in demo mode
2. To enable production features, add the optional API keys in Secrets
3. Refer to `GUIA_EXPORTACAO_PLATAFORMA.md` for detailed setup instructions
4. See `AUTHENTICATION_IMPLEMENTATION.md` for authentication setup guide

### November 15, 2025 - Sistema 100% Configurado e Operacional ✅
**Objetivo**: Conectar todas as integrações (Supabase Master, Supabase Cliente, Bigdatacorp) e ativar automação de forms.

**Ações Completadas**:
1. ✅ Instaladas todas as dependências npm (524 packages)
2. ✅ Sincronizado schema do banco de dados local via `drizzle-kit push`
3. ✅ Configuradas TODAS as variáveis de ambiente:
   - Backend Supabase Master: `SUPABASE_MASTER_URL`, `SUPABASE_MASTER_SERVICE_ROLE_KEY`
   - Frontend Supabase Master: `VITE_SUPABASE_MASTER_URL`, `VITE_SUPABASE_MASTER_ANON_KEY`
   - Supabase Cliente: `REACT_APP_SUPABASE_URL`, `REACT_APP_SUPABASE_ANON_KEY`
   - Bigdatacorp: `CHAVE_TOKEN`, `TOKEN_ID`
4. ✅ Workflow configurado e rodando (`npm run dev` na porta 5000)
5. ✅ Frontend com autenticação real ativa (tela de login)
6. ✅ Worker de automação iniciado com sucesso
7. ✅ Sistema detectando submissions do Supabase do Cliente (4 encontradas)
8. ✅ Cache global funcionando (1 submission processada com cache hit)
9. ✅ Criado `.gitignore` com exclusões adequadas
10. ✅ Deploy configurado para Replit Autoscale
11. ✅ Removidos arquivos temporários de investigação

**Status Atual**:
- 🟢 **Servidor**: Rodando na porta 5000
- 🟢 **Supabase Master**: Conectado (backend + frontend)
- 🟢 **Supabase Cliente**: Conectado (4 submissions encontradas)
- 🟢 **Bigdatacorp API**: Configurada e operacional
- 🟢 **Worker de Automação**: Ativo (intervalo: 5 minutos)
- 🟢 **Cache Global**: Funcionando (economia de 100% em CPFs reusados)
- 🟢 **Frontend**: Login real + Dashboard + Histórico + Forms
- 🟢 **API Health**: `/api/health` retornando status OK

**⚠️ Ação Pendente do Usuário**:
- Executar SQL `CREATE_FORMS_TRACKING_TABLE.sql` no painel do Supabase Master para habilitar rastreamento completo de submissions
- Após criar a tabela, reiniciar o servidor para aplicar mudanças

**Documentação Criada**:
- `INSTRUCOES_FINAIS_SETUP.md` - Guia completo de status e próximos passos
- `CREATE_FORMS_TRACKING_TABLE.sql` - SQL para criar tabela de tracking no Supabase Master