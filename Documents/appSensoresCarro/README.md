# App Sensores Carro - Android Automotive

Aplicação Android desenvolvida para o **Android Automotive OS** que exibe em tempo real a velocidade do veículo e a temperatura externa do ambiente.

## 📋 Descrição

Este projeto foi desenvolvido como parte de um trabalho acadêmico para a disciplina de Desenvolvimento Mobile. A aplicação utiliza a API do Android Car para acessar sensores do veículo e exibir informações em tempo real na interface.

### Funcionalidades

- ✅ **Medição de Velocidade**: Exibe a velocidade atual do veículo em km/h
- ✅ **Temperatura Externa**: Mostra a temperatura ambiente externa em °C
- ✅ **Atualização em Tempo Real**: Dados atualizados dinamicamente via callbacks
- ✅ **Interface Moderna**: Design limpo e responsivo

## 🛠️ Tecnologias Utilizadas

- **Kotlin** - Linguagem de programação
- **Android Automotive API** - Acesso aos sensores do veículo
- **Coroutines & Flow** - Programação assíncrona e reativa
- **AndroidX** - Bibliotecas modernas do Android
- **Material Design** - Design system do Google

## 📦 Requisitos

- **Android Studio** - Hedgehog | 2023.1.1 ou superior
- **Android Gradle Plugin (AGP)** - 8.12.1
- **Gradle** - 8.13
- **Kotlin** - 2.0.21
- **Min SDK** - 30 (Android 11)
- **Target SDK** - 36 (Android 14)
- **Compile SDK** - 36

## 🚀 Como Executar

### 1. Clonar o Repositório

```bash
git clone <url-do-repositorio>
cd appSensoresCarro
```

### 2. Abrir no Android Studio

1. Abra o Android Studio
2. Selecione **File > Open**
3. Navegue até a pasta do projeto e abra

### 3. Configurar Emulador Android Automotive

**Importante**: Este projeto requer um emulador do tipo **Android Automotive**, não um emulador de celular comum.

#### Criar Emulador Automotive:

1. **Tools > Device Manager**
2. Clique em **"Create Device"**
3. Selecione a categoria **"Automotive"**
4. Escolha **"Automotive (1024p landscape)"**
5. Selecione uma **System Image** com Android Automotive (API 30+)
   - Se não tiver, baixe em: **SDK Manager > SDK Platforms > Show Package Details > Android Automotive with Play Store**
6. Finalize a criação

### 4. Executar a Aplicação

1. Selecione o emulador Automotive criado
2. Clique em **Run** (▶️) ou pressione `Shift + F10`

## 🧪 Como Testar

### Testar Velocidade

1. Com o emulador rodando, clique nos **três pontos (⋯)** na barra lateral
2. Vá em **Car Data > VHAL Properties**
3. Procure por **"PERF_VEHICLE_SPEED"** ou **"Vehicle Speed"**
4. Clique no ícone de **lápis (✏️)** para editar
5. Digite um valor (em m/s - será convertido para km/h)
6. Clique em **OK**
7. A velocidade deve atualizar na tela

### Testar Temperatura Externa

1. No mesmo menu **Car Data > VHAL Properties**
2. Procure por **"ENV_OUTSIDE_TEMPERATURE"** ou **"Outside Temperature"**
3. Clique no ícone de **lápis (✏️)** para editar
4. Digite um valor (ex: 25.0 para 25°C)
5. Clique em **OK**
6. A temperatura deve atualizar na tela

## 📱 Estrutura do Projeto

```
appSensoresCarro/
├── car/                          # Módulo principal da aplicação
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/appsensorescarro/
│   │   │   │   ├── MainActivity.kt      # Activity principal
│   │   │   │   └── SensorService.kt      # Serviço de sensores
│   │   │   ├── res/
│   │   │   │   └── layout/
│   │   │   │       └── activity_main.xml # Layout da interface
│   │   │   └── AndroidManifest.xml
│   │   └── test/
│   └── build.gradle.kts
├── gradle/
│   └── libs.versions.toml        # Versões das dependências
├── build.gradle.kts              # Build do projeto raiz
└── settings.gradle.kts           # Configurações do Gradle
```

## 🔑 Permissões Necessárias

O aplicativo requer as seguintes permissões do Android Car:

- `android.car.permission.CAR_SPEED` - Acesso à velocidade do veículo
- `android.car.permission.CAR_EXTERIOR_ENVIRONMENT` - Acesso à temperatura externa

Essas permissões são solicitadas automaticamente na primeira execução.

## 📸 Interface

A interface exibe:

- **Título**: "Medição de Velocidade Atual"
- **Nome do Aluno**: Victor Augusto Ferreira dos Santos
- **Velocidade**: Valor em km/h (cor verde, tamanho grande)
- **Temperatura**: Valor em °C (cor laranja, tamanho grande)
- **Rótulo**: "Velocidade Atual"

### Personalização

O layout pode ser personalizado editando `car/src/main/res/layout/activity_main.xml`.

## 🐛 Troubleshooting

### Emulador não mostra "Car Data"

- Certifique-se de estar usando um emulador **Automotive**, não um emulador de celular
- Verifique se a System Image instalada é do tipo Automotive

### Valores não atualizam

- Verifique o **Logcat** filtrando por `SensorService`
- Confirme que as permissões foram concedidas
- Reinicie o serviço: pare e inicie o app novamente

### Erro de compilação

- Sincronize o projeto: **File > Sync Project with Gradle Files**
- Limpe o projeto: **Build > Clean Project**
- Reconstrua: **Build > Rebuild Project**

## 👨‍💻 Desenvolvedor

**Victor Augusto Ferreira dos Santos**

## 📄 Licença

Este projeto foi desenvolvido para fins acadêmicos.

## 📚 Referências

- [Android Automotive Documentation](https://developer.android.com/training/cars)
- [Android Car API](https://developer.android.com/reference/android/car/package-summary)
- [Kotlin Coroutines](https://kotlinlang.org/docs/coroutines-overview.html)

---

**Desenvolvido com ❤️ para Android Automotive OS**

