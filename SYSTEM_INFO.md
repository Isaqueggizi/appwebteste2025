# ClinicaMais - Sistema de Gestão de Clínica Odontológica

## 🦷 Visão Geral

ClinicaMais é um sistema completo e moderno de gestão para clínicas odontológicas, desenvolvido com tecnologias de ponta para oferecer uma experiência profissional e eficiente.

## ✨ Funcionalidades Principais

### 1. **Sistema de Autenticação**
- Login seguro com nome de usuário e senha
- Registro de novos usuários
- Controle de acesso baseado em funções (Paciente, Profissional, Administrador)
- Primeiro usuário registrado automaticamente se torna administrador

### 2. **Agendamento de Consultas**
- Visualização de todos os agendamentos
- Status de consultas (Agendado, Confirmado, Concluído, Cancelado, Faltou)
- Filtros por data e profissional
- Gestão completa de horários

### 3. **Cadastro de Pacientes**
- Registro completo de informações pessoais
- Histórico odontológico
- Informações de emergência
- Dados de seguro

### 4. **Cadastro de Profissionais**
- Perfis de dentistas e equipe
- Especialidades odontológicas
- Número de registro profissional (CRO)
- Horários de trabalho

### 5. **Prontuário Eletrônico**
- Registro digital de tratamentos
- Diagnósticos e prescrições
- Anexos de documentos e imagens
- Histórico completo do paciente

### 6. **Gestão Financeira**
- Controle de pagamentos
- Orçamentos de tratamentos
- Status de pagamento (Pendente, Pago, Parcial, Cancelado)
- Relatórios financeiros

### 7. **Catálogo de Tratamentos**
- Lista de procedimentos odontológicos
- Preços padrão
- Duração estimada
- Descrições detalhadas

### 8. **Sistema de Notícias**
- Publicação de atualizações da clínica
- Dicas de saúde bucal
- Promoções e novidades
- Gestão de conteúdo para administradores

### 9. **Painel Administrativo**
- Gerenciamento de usuários
- Alteração de funções e permissões
- Estatísticas do sistema
- Visão geral da clínica

## 🎨 Design

### Paleta de Cores
- **Cor Principal**: Azul Turquesa (#00BCD4) - Transmite confiança e modernidade
- **Cor Secundária**: Branco Puro (#FFFFFF) - Limpeza e profissionalismo
- **Cor de Destaque**: Verde Menta (#4CAF50) - Ações positivas e confirmações

### Elementos Visuais
- Bordas arredondadas suaves (8-12px)
- Sombras sutis em camadas
- Ícones minimalistas em estilo line art
- Transições fluidas (0.3s ease)
- Layout responsivo com grid
- Navegação lateral retrátil
- Espaçamento generoso (16-24px)

## 🔐 Controle de Acesso

### Funções de Usuário

#### **Paciente**
- Visualizar próprios agendamentos
- Visualizar próprio prontuário
- Visualizar próprias transações financeiras
- Acessar notícias publicadas
- Visualizar tratamentos disponíveis

#### **Profissional**
- Todas as permissões de Paciente
- Visualizar todos os pacientes
- Gerenciar agendamentos
- Criar e editar prontuários
- Visualizar informações financeiras dos pacientes

#### **Administrador**
- Todas as permissões de Profissional
- Gerenciar usuários e permissões
- Gerenciar profissionais e especialidades
- Gerenciar tratamentos e preços
- Controle financeiro completo
- Publicar e gerenciar notícias
- Acesso total ao sistema

## 🗄️ Estrutura do Banco de Dados

### Tabelas Principais
1. **profiles** - Perfis de usuários com funções
2. **specialties** - Especialidades odontológicas
3. **professionals** - Informações de profissionais
4. **patients** - Dados de pacientes
5. **appointments** - Agendamentos de consultas
6. **treatments** - Catálogo de tratamentos
7. **medical_records** - Prontuários eletrônicos
8. **financial_transactions** - Transações financeiras
9. **news_posts** - Notícias e atualizações

### Segurança
- Row Level Security (RLS) habilitado em todas as tabelas
- Políticas de acesso baseadas em funções
- Funções auxiliares para verificação de permissões
- Armazenamento seguro de imagens médicas

## 🚀 Primeiros Passos

### 1. Criar Primeira Conta
- Acesse a página de registro
- Crie sua conta (será automaticamente administrador)
- Faça login no sistema

### 2. Configurar Especialidades
- Acesse o painel administrativo
- Cadastre as especialidades odontológicas da clínica

### 3. Cadastrar Profissionais
- Registre os dentistas e equipe
- Associe especialidades
- Configure horários de trabalho

### 4. Cadastrar Tratamentos
- Liste os procedimentos oferecidos
- Defina preços e durações
- Adicione descrições

### 5. Começar a Usar
- Cadastre pacientes
- Agende consultas
- Registre prontuários
- Gerencie finanças

## 📊 Dashboard

O dashboard principal exibe:
- Total de pacientes cadastrados
- Total de agendamentos
- Agendamentos do dia
- Pagamentos pendentes
- Receita total
- Acesso rápido às funcionalidades principais

## 🔧 Tecnologias Utilizadas

- **Frontend**: React + TypeScript
- **UI**: shadcn/ui + Tailwind CSS
- **Backend**: Supabase
- **Banco de Dados**: PostgreSQL
- **Autenticação**: Supabase Auth
- **Armazenamento**: Supabase Storage

## 📝 Observações Importantes

1. **Primeiro Usuário**: O primeiro usuário registrado no sistema automaticamente recebe a função de administrador.

2. **Alteração de Funções**: Apenas administradores podem alterar as funções de outros usuários através do painel administrativo.

3. **Segurança de Dados**: Todos os dados sensíveis são protegidos por políticas de segurança em nível de linha (RLS).

4. **Imagens Médicas**: O sistema suporta upload de imagens e documentos médicos com limite de 1MB por arquivo.

5. **Notícias**: Apenas notícias marcadas como "publicadas" são visíveis para usuários não-administradores.

## 🎯 Próximos Passos para Expansão

- Implementar formulários completos de CRUD para todas as entidades
- Adicionar calendário visual para agendamentos
- Implementar sistema de notificações
- Adicionar relatórios e gráficos avançados
- Implementar busca e filtros avançados
- Adicionar exportação de dados (PDF, Excel)
- Implementar sistema de lembretes por email/SMS
- Adicionar dashboard personalizado por função de usuário

## 📞 Suporte

Para suporte ou dúvidas sobre o sistema, entre em contato com o administrador da clínica.

---

**ClinicaMais** - Gestão Profissional para Clínicas Odontológicas Modernas
