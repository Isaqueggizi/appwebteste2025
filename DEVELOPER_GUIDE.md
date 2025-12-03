# 👨‍💻 Guia do Desenvolvedor - ClinicaMais

## 🚀 Início Rápido

### Estrutura do Projeto

```
src/
├── components/          # Componentes React
│   ├── auth/           # Componentes de autenticação
│   ├── layout/         # Layouts (DashboardLayout)
│   └── ui/             # Componentes shadcn/ui
├── contexts/           # Contextos React (AuthContext)
├── db/                 # Camada de acesso ao banco
│   ├── api.ts         # Funções de API
│   └── supabase.ts    # Cliente Supabase
├── pages/              # Páginas da aplicação
├── types/              # Definições TypeScript
├── utils/              # Utilitários
│   ├── imageCompression.ts
│   ├── dateUtils.ts
│   ├── currencyUtils.ts
│   └── validationUtils.ts
└── App.tsx             # Componente principal
```

---

## 🔐 Autenticação

### Usar o AuthContext

```typescript
import { useAuth } from '@/contexts/AuthContext';

function MyComponent() {
  const { user, profile, signOut } = useAuth();
  
  // Verificar se está autenticado
  if (!user) return <div>Não autenticado</div>;
  
  // Acessar dados do perfil
  console.log(profile?.role); // 'patient' | 'professional' | 'admin'
  
  // Fazer logout
  const handleLogout = async () => {
    await signOut();
  };
}
```

### Proteger Rotas

```typescript
import ProtectedRoute from '@/components/auth/ProtectedRoute';

<ProtectedRoute allowedRoles={['admin']}>
  <AdminPage />
</ProtectedRoute>
```

---

## 💾 Acesso ao Banco de Dados

### Importar Funções da API

```typescript
import {
  getAllPatients,
  createPatient,
  updatePatient,
  deletePatient,
  getPatientSummary,
} from '@/db/api';
```

### Exemplo: Listar Pacientes

```typescript
import { useEffect, useState } from 'react';
import { getAllPatients } from '@/db/api';
import type { Patient } from '@/types/types';

function PatientsList() {
  const [patients, setPatients] = useState<Patient[]>([]);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    loadPatients();
  }, []);
  
  const loadPatients = async () => {
    try {
      const data = await getAllPatients();
      setPatients(data);
    } catch (error) {
      console.error('Erro ao carregar pacientes:', error);
    } finally {
      setLoading(false);
    }
  };
  
  if (loading) return <div>Carregando...</div>;
  
  return (
    <div>
      {patients.map(patient => (
        <div key={patient.id}>{patient.profile?.full_name}</div>
      ))}
    </div>
  );
}
```

### Exemplo: Criar Paciente

```typescript
import { createPatient } from '@/db/api';
import { useToast } from '@/hooks/use-toast';

function CreatePatientForm() {
  const { toast } = useToast();
  
  const handleSubmit = async (formData: any) => {
    try {
      await createPatient(formData);
      toast({
        title: 'Sucesso',
        description: 'Paciente cadastrado com sucesso!',
      });
    } catch (error: any) {
      toast({
        title: 'Erro',
        description: error.message,
        variant: 'destructive',
      });
    }
  };
}
```

---

## 🖼️ Upload de Imagens

### Usar o Utilitário de Compressão

```typescript
import { processImage, validateFileName } from '@/utils/imageCompression';
import { uploadMedicalImage } from '@/db/api';
import { useToast } from '@/hooks/use-toast';

function ImageUpload() {
  const { toast } = useToast();
  
  const handleFileChange = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;
    
    // Validar nome do arquivo
    const validation = validateFileName(file.name);
    if (!validation.valid) {
      toast({
        title: 'Erro',
        description: validation.error,
        variant: 'destructive',
      });
      return;
    }
    
    try {
      // Processar e comprimir imagem
      const result = await processImage(file);
      
      if (result.wasCompressed) {
        toast({
          title: 'Imagem Comprimida',
          description: `Tamanho reduzido de ${formatFileSize(result.originalSize)} para ${formatFileSize(result.compressedSize)}`,
        });
      }
      
      // Upload para o Supabase
      const url = await uploadMedicalImage(result.file, `patient/${patientId}`);
      
      toast({
        title: 'Sucesso',
        description: 'Imagem enviada com sucesso!',
      });
    } catch (error: any) {
      toast({
        title: 'Erro',
        description: error.message,
        variant: 'destructive',
      });
    }
  };
  
  return (
    <input
      type="file"
      accept="image/*"
      onChange={handleFileChange}
    />
  );
}
```

---

## 📅 Formatação de Datas

### Usar Utilitários de Data

```typescript
import {
  formatDateBR,
  formatDateTimeBR,
  calculateAge,
  formatRelativeDate,
} from '@/utils/dateUtils';

function PatientInfo({ patient }) {
  return (
    <div>
      <p>Data de Nascimento: {formatDateBR(patient.date_of_birth)}</p>
      <p>Idade: {calculateAge(patient.date_of_birth)} anos</p>
      <p>Último Agendamento: {formatRelativeDate(patient.last_appointment)}</p>
    </div>
  );
}
```

---

## 💰 Formatação de Valores

### Usar Utilitários de Moeda

```typescript
import {
  formatCurrency,
  calculateInstallments,
  formatInstallmentInfo,
} from '@/utils/currencyUtils';

function TreatmentPrice({ treatment }) {
  const { installmentValue } = calculateInstallments(treatment.default_price, 10);
  
  return (
    <div>
      <p>Preço: {formatCurrency(treatment.default_price)}</p>
      <p>Parcelado: {formatInstallmentInfo(treatment.default_price, 10)}</p>
      <p>Valor da Parcela: {formatCurrency(installmentValue)}</p>
    </div>
  );
}
```

---

## ✅ Validação de Formulários

### Usar Utilitários de Validação

```typescript
import {
  validateCPF,
  validateEmail,
  validatePhone,
  formatCPF,
  formatPhone,
} from '@/utils/validationUtils';
import { useState } from 'react';

function PatientForm() {
  const [errors, setErrors] = useState<Record<string, string>>({});
  
  const validateForm = (data: any) => {
    const newErrors: Record<string, string> = {};
    
    if (!validateEmail(data.email)) {
      newErrors.email = 'Email inválido';
    }
    
    if (!validateCPF(data.cpf)) {
      newErrors.cpf = 'CPF inválido';
    }
    
    if (!validatePhone(data.phone)) {
      newErrors.phone = 'Telefone inválido';
    }
    
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };
  
  const handleSubmit = (data: any) => {
    if (!validateForm(data)) return;
    
    // Formatar dados antes de enviar
    const formattedData = {
      ...data,
      cpf: formatCPF(data.cpf),
      phone: formatPhone(data.phone),
    };
    
    // Enviar dados...
  };
}
```

---

## 🔍 Busca e Filtros

### Buscar Pacientes

```typescript
import { searchPatients } from '@/db/api';
import { useState } from 'react';

function PatientSearch() {
  const [searchTerm, setSearchTerm] = useState('');
  const [results, setResults] = useState([]);
  
  const handleSearch = async () => {
    if (!searchTerm) return;
    
    try {
      const data = await searchPatients(searchTerm);
      setResults(data);
    } catch (error) {
      console.error('Erro na busca:', error);
    }
  };
  
  return (
    <div>
      <input
        type="text"
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
        placeholder="Buscar por nome, email ou telefone"
      />
      <button onClick={handleSearch}>Buscar</button>
      
      {results.map(patient => (
        <div key={patient.id}>{patient.full_name}</div>
      ))}
    </div>
  );
}
```

---

## 📊 Verificar Conflitos de Agendamento

```typescript
import { checkAppointmentConflict } from '@/db/api';
import { useToast } from '@/hooks/use-toast';

function AppointmentForm() {
  const { toast } = useToast();
  
  const handleSubmit = async (data: any) => {
    // Verificar conflito antes de criar
    const hasConflict = await checkAppointmentConflict(
      data.professional_id,
      data.appointment_date,
      data.start_time,
      data.end_time
    );
    
    if (hasConflict) {
      toast({
        title: 'Conflito de Horário',
        description: 'Já existe um agendamento neste horário',
        variant: 'destructive',
      });
      return;
    }
    
    // Criar agendamento...
  };
}
```

---

## 📈 Obter Resumos e Estatísticas

### Resumo do Paciente

```typescript
import { getPatientSummary } from '@/db/api';

function PatientDashboard({ patientId }) {
  const [summary, setSummary] = useState(null);
  
  useEffect(() => {
    loadSummary();
  }, [patientId]);
  
  const loadSummary = async () => {
    const data = await getPatientSummary(patientId);
    setSummary(data);
  };
  
  if (!summary) return <div>Carregando...</div>;
  
  return (
    <div>
      <h2>{summary.patient.profile.full_name}</h2>
      <p>Total de Consultas: {summary.statistics.appointments_count}</p>
      <p>Total Gasto: {formatCurrency(summary.statistics.total_spent)}</p>
      <p>Pendente: {formatCurrency(summary.statistics.pending_amount)}</p>
    </div>
  );
}
```

### Resumo Financeiro

```typescript
import { getFinancialSummary } from '@/db/api';
import { formatCurrency } from '@/utils/currencyUtils';

function FinancialReport() {
  const [summary, setSummary] = useState(null);
  
  useEffect(() => {
    loadSummary();
  }, []);
  
  const loadSummary = async () => {
    const startDate = '2025-12-01';
    const endDate = '2025-12-31';
    const data = await getFinancialSummary(startDate, endDate);
    setSummary(data);
  };
  
  if (!summary) return <div>Carregando...</div>;
  
  return (
    <div>
      <h2>Relatório Financeiro - Dezembro 2025</h2>
      <p>Receita Total: {formatCurrency(summary.summary.total_revenue)}</p>
      <p>Pendente: {formatCurrency(summary.summary.total_pending)}</p>
      <p>Cancelado: {formatCurrency(summary.summary.total_cancelled)}</p>
      <p>Total de Pagamentos: {summary.summary.payments_count}</p>
    </div>
  );
}
```

---

## 🎨 Componentes UI

### Usar shadcn/ui

```typescript
import { Button } from '@/components/ui/button';
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { Badge } from '@/components/ui/badge';

function MyComponent() {
  return (
    <Card>
      <CardHeader>
        <CardTitle>Título do Card</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="space-y-4">
          <div>
            <Label htmlFor="name">Nome</Label>
            <Input id="name" placeholder="Digite o nome" />
          </div>
          
          <Button>Salvar</Button>
          
          <Badge>Status</Badge>
        </div>
      </CardContent>
    </Card>
  );
}
```

---

## 🔔 Notificações Toast

```typescript
import { useToast } from '@/hooks/use-toast';

function MyComponent() {
  const { toast } = useToast();
  
  const showSuccess = () => {
    toast({
      title: 'Sucesso',
      description: 'Operação realizada com sucesso!',
    });
  };
  
  const showError = () => {
    toast({
      title: 'Erro',
      description: 'Ocorreu um erro na operação.',
      variant: 'destructive',
    });
  };
  
  const showWarning = () => {
    toast({
      title: 'Atenção',
      description: 'Verifique os dados antes de continuar.',
    });
  };
}
```

---

## 🎯 Boas Práticas

### 1. Sempre Validar Dados

```typescript
// ❌ Ruim
const handleSubmit = async (data: any) => {
  await createPatient(data);
};

// ✅ Bom
const handleSubmit = async (data: any) => {
  if (!validateEmail(data.email)) {
    toast({ title: 'Email inválido', variant: 'destructive' });
    return;
  }
  
  try {
    await createPatient(data);
    toast({ title: 'Sucesso!' });
  } catch (error: any) {
    toast({ title: 'Erro', description: error.message, variant: 'destructive' });
  }
};
```

### 2. Usar Loading States

```typescript
// ✅ Bom
function MyComponent() {
  const [loading, setLoading] = useState(true);
  const [data, setData] = useState([]);
  
  useEffect(() => {
    loadData();
  }, []);
  
  const loadData = async () => {
    setLoading(true);
    try {
      const result = await fetchData();
      setData(result);
    } finally {
      setLoading(false);
    }
  };
  
  if (loading) return <Skeleton />;
  
  return <div>{/* Renderizar dados */}</div>;
}
```

### 3. Formatar Dados para Exibição

```typescript
// ✅ Bom
import { formatDateBR, formatCurrency } from '@/utils';

function TransactionItem({ transaction }) {
  return (
    <div>
      <p>Data: {formatDateBR(transaction.payment_date)}</p>
      <p>Valor: {formatCurrency(transaction.amount)}</p>
    </div>
  );
}
```

### 4. Usar TypeScript Corretamente

```typescript
// ✅ Bom
import type { Patient, Appointment } from '@/types/types';

function PatientAppointments({ patient }: { patient: Patient }) {
  const [appointments, setAppointments] = useState<Appointment[]>([]);
  
  // TypeScript vai ajudar com autocomplete e validação
}
```

---

## 🐛 Debugging

### Logs Úteis

```typescript
// Logar erros de API
try {
  await someApiCall();
} catch (error) {
  console.error('API Error:', error);
  console.error('Stack:', error.stack);
}

// Logar dados de formulário
const handleSubmit = (data: any) => {
  console.log('Form Data:', data);
  // ...
};
```

### React DevTools

Use o React DevTools para inspecionar:
- Estado dos componentes
- Props
- Contextos
- Performance

---

## 📚 Recursos Adicionais

- **Supabase Docs**: https://supabase.com/docs
- **shadcn/ui Docs**: https://ui.shadcn.com
- **React Docs**: https://react.dev
- **TypeScript Docs**: https://www.typescriptlang.org/docs

---

**Última Atualização:** 03/12/2025
