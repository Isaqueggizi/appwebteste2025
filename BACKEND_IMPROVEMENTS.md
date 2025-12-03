# 🚀 Melhorias do Backend - ClinicaMais

## 📋 Resumo das Melhorias

Este documento descreve todas as melhorias e novas funcionalidades adicionadas ao backend do sistema ClinicaMais.

---

## 🔧 Funções RPC Avançadas

### 1. **check_appointment_conflict**
Verifica se existe conflito de horário para agendamentos.

**Parâmetros:**
- `p_professional_id`: ID do profissional
- `p_appointment_date`: Data do agendamento
- `p_start_time`: Horário de início
- `p_end_time`: Horário de término
- `p_exclude_appointment_id`: ID do agendamento a excluir da verificação (opcional)

**Retorno:** `boolean` - `true` se houver conflito, `false` caso contrário

**Uso:**
```typescript
const hasConflict = await checkAppointmentConflict(
  professionalId,
  '2025-12-10',
  '14:00',
  '15:00'
);
```

---

### 2. **get_patient_summary**
Retorna um resumo completo das informações do paciente.

**Parâmetros:**
- `p_patient_id`: ID do paciente

**Retorno:** Objeto JSON com:
- Dados do paciente
- Total de agendamentos
- Data do último agendamento
- Total gasto
- Valor pendente
- Total de prontuários

**Uso:**
```typescript
const summary = await getPatientSummary(patientId);
console.log(summary.statistics.total_spent);
```

---

### 3. **get_financial_summary**
Gera resumo financeiro por período.

**Parâmetros:**
- `p_start_date`: Data inicial
- `p_end_date`: Data final

**Retorno:** Objeto JSON com:
- Receita total (pagamentos confirmados)
- Total pendente
- Total cancelado
- Quantidade de pagamentos
- Quantidade de orçamentos

**Uso:**
```typescript
const summary = await getFinancialSummary('2025-12-01', '2025-12-31');
console.log(summary.summary.total_revenue);
```

---

### 4. **search_patients**
Busca avançada de pacientes por nome, email ou telefone.

**Parâmetros:**
- `p_search_term`: Termo de busca

**Retorno:** Array de pacientes com informações completas

**Uso:**
```typescript
const patients = await searchPatients('João');
```

---

### 5. **get_available_time_slots**
Retorna horários disponíveis para agendamento.

**Parâmetros:**
- `p_professional_id`: ID do profissional
- `p_date`: Data desejada
- `p_duration_minutes`: Duração da consulta (padrão: 30 minutos)

**Retorno:** Array de horários com status de disponibilidade

**Uso:**
```typescript
const slots = await getAvailableTimeSlots(professionalId, '2025-12-10', 30);
```

---

### 6. **get_professional_schedule**
Retorna a agenda completa do profissional.

**Parâmetros:**
- `p_professional_id`: ID do profissional
- `p_start_date`: Data inicial
- `p_end_date`: Data final

**Retorno:** Array de agendamentos com informações dos pacientes

**Uso:**
```typescript
const schedule = await getProfessionalSchedule(
  professionalId,
  '2025-12-01',
  '2025-12-31'
);
```

---

## 📊 Views do Banco de Dados

### 1. **patient_full_info**
Visão completa dos pacientes com estatísticas agregadas.

**Campos incluídos:**
- Dados pessoais completos
- Total de agendamentos
- Data do último agendamento
- Total de prontuários
- Total pago
- Total pendente

**Uso:**
```typescript
const patients = await getAllPatientsFullInfo();
```

---

### 2. **appointment_details**
Detalhes completos de agendamentos com informações relacionadas.

**Campos incluídos:**
- Dados do agendamento
- Informações completas do paciente
- Informações completas do profissional
- Especialidade
- Número de registro (CRO)

**Uso:**
```typescript
const appointments = await getAllAppointmentDetails();
```

---

### 3. **financial_overview**
Visão geral financeira com todas as relações.

**Campos incluídos:**
- Dados da transação
- Informações do paciente
- Informações do tratamento
- Data e horário do agendamento relacionado

**Uso:**
```typescript
const overview = await getFinancialOverview();
```

---

## 🛡️ Triggers e Validações

### 1. **validate_appointment_time_trigger**
Valida automaticamente os horários de agendamento.

**Validações:**
- Horário de término deve ser posterior ao início
- Não pode haver conflito com outros agendamentos do mesmo profissional
- Lança exceção com mensagem clara em caso de erro

---

### 2. **update_news_published_at_trigger**
Atualiza automaticamente a data de publicação de notícias.

**Comportamento:**
- Define `published_at` quando a notícia é publicada
- Remove `published_at` quando a notícia é despublicada

---

### 3. **update_updated_at_trigger**
Atualiza automaticamente o campo `updated_at` em todas as tabelas.

---

## 🔍 Índices de Performance

Índices adicionados para otimizar consultas:

- `idx_appointments_status`: Busca por status de agendamento
- `idx_appointments_date_time`: Busca por data e horário
- `idx_financial_transactions_status`: Busca por status de pagamento
- `idx_financial_transactions_date`: Busca por data de pagamento
- `idx_medical_records_date`: Busca por data de prontuário
- `idx_profiles_email`: Busca por email
- `idx_profiles_phone`: Busca por telefone

---

## ✅ Constraints de Validação

### 1. **profiles_email_check**
Valida formato de email usando regex.

### 2. **financial_transactions_amount_positive**
Garante que valores monetários sejam positivos.

### 3. **treatments_price_positive**
Garante que preços de tratamentos sejam positivos.

---

## 🧰 Funções Auxiliares

### 1. **calculate_age(birth_date)**
Calcula a idade a partir da data de nascimento.

**Uso:**
```sql
SELECT calculate_age('1990-01-01'); -- Retorna 35
```

---

### 2. **format_phone_br(phone)**
Formata telefone no padrão brasileiro.

**Uso:**
```sql
SELECT format_phone_br('11987654321'); -- Retorna (11) 98765-4321
```

---

## 📦 Novas Funções da API

### Funções de Consulta Avançada

1. **getAppointmentsByStatus(status)**: Filtra agendamentos por status
2. **getUpcomingAppointments(limit)**: Próximos agendamentos
3. **getPendingPayments()**: Pagamentos pendentes
4. **getRecentMedicalRecords(limit)**: Prontuários recentes

### Exemplo de Uso:
```typescript
// Buscar próximos agendamentos
const upcoming = await getUpcomingAppointments(5);

// Buscar pagamentos pendentes
const pending = await getPendingPayments();

// Buscar agendamentos confirmados
const confirmed = await getAppointmentsByStatus('confirmed');
```

---

## 🖼️ Utilitários de Imagem

### **imageCompression.ts**

Funções para processamento de imagens:

1. **validateFileName(fileName)**: Valida nome do arquivo
2. **generateSafeFileName(originalName)**: Gera nome seguro
3. **processImage(file)**: Comprime imagem automaticamente
4. **formatFileSize(bytes)**: Formata tamanho do arquivo
5. **validateFiles(files)**: Valida múltiplos arquivos

**Características:**
- Compressão automática para arquivos > 1MB
- Redimensionamento inteligente (máx: 1920x1080)
- Remoção de caracteres especiais dos nomes
- Validação de tipos de arquivo

**Exemplo:**
```typescript
import { processImage, formatFileSize } from '@/utils/imageCompression';

const result = await processImage(file);
console.log(`Original: ${formatFileSize(result.originalSize)}`);
console.log(`Comprimido: ${formatFileSize(result.compressedSize)}`);
```

---

## 📅 Utilitários de Data

### **dateUtils.ts**

Funções para manipulação de datas:

1. **formatDateBR(date)**: Formata data (DD/MM/AAAA)
2. **formatDateTimeBR(date)**: Formata data e hora
3. **formatTime(time)**: Formata horário (HH:MM)
4. **calculateAge(birthDate)**: Calcula idade
5. **isToday(date)**: Verifica se é hoje
6. **isFuture(date)**: Verifica se é futuro
7. **isPast(date)**: Verifica se é passado
8. **getDayName(date)**: Nome do dia da semana
9. **getMonthName(date)**: Nome do mês
10. **addDays(date, days)**: Adiciona dias
11. **formatRelativeDate(date)**: Formato relativo (hoje, ontem, etc.)

**Exemplo:**
```typescript
import { formatDateBR, calculateAge, formatRelativeDate } from '@/utils/dateUtils';

console.log(formatDateBR('2025-12-10')); // 10/12/2025
console.log(calculateAge('1990-01-01')); // 35
console.log(formatRelativeDate(new Date())); // Hoje
```

---

## 💰 Utilitários de Moeda

### **currencyUtils.ts**

Funções para valores monetários:

1. **formatCurrency(value)**: Formata para R$ 1.234,56
2. **parseCurrency(value)**: Converte string para número
3. **isValidCurrency(value)**: Valida formato
4. **formatCurrencyInput(value)**: Formata durante digitação
5. **calculatePercentage(value, total)**: Calcula porcentagem
6. **formatPercentage(value)**: Formata porcentagem
7. **calculateDiscount(price, percent)**: Calcula desconto
8. **applyDiscount(price, percent)**: Aplica desconto
9. **calculateInstallments(total, installments, interest)**: Calcula parcelas
10. **sumCurrency(...values)**: Soma valores
11. **averageCurrency(...values)**: Média de valores
12. **formatCompactCurrency(value)**: Formato compacto (1K, 1M)

**Exemplo:**
```typescript
import { formatCurrency, calculateInstallments } from '@/utils/currencyUtils';

console.log(formatCurrency(1234.56)); // R$ 1.234,56

const { installmentValue } = calculateInstallments(1000, 10, 0);
console.log(formatCurrency(installmentValue)); // R$ 100,00
```

---

## ✔️ Utilitários de Validação

### **validationUtils.ts**

Funções para validação de dados:

1. **validateCPF(cpf)**: Valida CPF brasileiro
2. **formatCPF(cpf)**: Formata CPF
3. **validatePhone(phone)**: Valida telefone
4. **formatPhone(phone)**: Formata telefone
5. **validateEmail(email)**: Valida email
6. **validateCEP(cep)**: Valida CEP
7. **formatCEP(cep)**: Formata CEP
8. **validateBirthDate(date)**: Valida data de nascimento
9. **validatePassword(password)**: Valida senha
10. **validateStrongPassword(password)**: Valida senha forte
11. **validateUsername(username)**: Valida nome de usuário
12. **validateCRO(cro)**: Valida número de CRO
13. **formatCRO(cro)**: Formata CRO
14. **validateTime(time)**: Valida horário
15. **validateTimeRange(start, end)**: Valida intervalo de tempo
16. **validateRequired(value, fieldName)**: Valida campo obrigatório
17. **validatePositiveNumber(value, fieldName)**: Valida número positivo
18. **sanitizeString(value)**: Remove caracteres perigosos

**Exemplo:**
```typescript
import { validateCPF, formatPhone, validateEmail } from '@/utils/validationUtils';

console.log(validateCPF('123.456.789-00')); // true/false
console.log(formatPhone('11987654321')); // (11) 98765-4321
console.log(validateEmail('user@example.com')); // true
```

---

## 🎯 Benefícios das Melhorias

### Performance
- ✅ Índices otimizados para consultas frequentes
- ✅ Views pré-calculadas para dados agregados
- ✅ Queries otimizadas com joins eficientes

### Segurança
- ✅ Validações em nível de banco de dados
- ✅ Constraints para integridade de dados
- ✅ Sanitização de inputs
- ✅ Validação de nomes de arquivo

### Usabilidade
- ✅ Funções utilitárias prontas para uso
- ✅ Formatação automática de dados
- ✅ Validações com mensagens claras
- ✅ Compressão automática de imagens

### Manutenibilidade
- ✅ Código bem documentado
- ✅ Funções reutilizáveis
- ✅ Separação de responsabilidades
- ✅ Padrões consistentes

---

## 📝 Próximos Passos Recomendados

1. **Implementar formulários completos** usando os utilitários de validação
2. **Adicionar upload de imagens** usando o utilitário de compressão
3. **Criar relatórios financeiros** usando as funções de resumo
4. **Implementar busca avançada** usando as funções RPC
5. **Adicionar calendário visual** usando as funções de horários disponíveis
6. **Criar dashboard com gráficos** usando as views e funções de agregação

---

## 🔗 Referências Rápidas

### Importações Comuns

```typescript
// API do banco de dados
import {
  checkAppointmentConflict,
  getPatientSummary,
  getFinancialSummary,
  searchPatients,
  getAvailableTimeSlots,
} from '@/db/api';

// Utilitários
import { processImage, formatFileSize } from '@/utils/imageCompression';
import { formatDateBR, calculateAge } from '@/utils/dateUtils';
import { formatCurrency, calculateInstallments } from '@/utils/currencyUtils';
import { validateCPF, validateEmail, formatPhone } from '@/utils/validationUtils';
```

---

**Documentação atualizada em:** 03/12/2025
**Versão do Sistema:** 1.1.0
