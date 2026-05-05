# Padrões de Código

Esta página reúne todas as convenções obrigatórias de código adotadas no **ComicVineApp**.

---

## 📑 Sumário

- [Configure Component](#configure-component)
- [Completion result](#completion-result)
- [ViewModel & State Management](#viewmodel--state-management)
- [BaseUIComponents Usage](#baseuicomponents-usage)
- [Enum](#enum)
- [Fixtures](#fixtures)
- [Async/Threading](#asyncthreading)
- [Layout & Preview](#layout--preview)

---

## Configure Component

Sempre utilize métodos `configure` ou `init` com Model em Views SwiftUI, evitando inicializações diretas com múltiplos parâmetros.

### ✅ Válido

```swift
struct CharacterCardView: View {
    let model: CharacterCardModel

    var body: some View {
        VStack {
            Text(model.name)
            AsyncImage(url: model.imageURL)
        }
    }
}
```

### ❌ Inválido

```swift
struct CharacterCardView: View {
    let name: String
    let imageURL: URL

    var body: some View {
        VStack {
            Text(name)
            AsyncImage(url: imageURL)
        }
    }
}
```

---

## Completion result

Sempre utilize `Result<T, E>` ou `async/await` nas funções assíncronas, evitando callbacks com parâmetros opcionais.

### ✅ Válido

```swift
func loadData() async -> Result<[Character], Error> {
    do {
        let result = try await service.fetchCharacters()
        return .success(result)
    } catch {
        return .failure(error)
    }
}
```

### ❌ Inválido

```swift
func loadData(completion: @escaping ([Character]?, Error?) -> Void) {
    service.fetchCharacters { data, error in
        completion(data, error)
    }
}
```

---

## ViewModel & State Management

Os ViewModels devem adotar o protocolo `ObservableObject` e expor estados via propriedades `@Published`.

Use `@MainActor` para garantir atualizações seguras na UI.

### ✅ Válido

```swift
@MainActor
final class CharacterListViewModel: ObservableObject {
    @Published var characters: [Character] = []
    @Published var isLoading = false

    private let useCase: FetchCharactersUseCase

    init(useCase: FetchCharactersUseCase) {
        self.useCase = useCase
    }

    func load() async {
        isLoading = true
        defer { isLoading = false }
        do {
            let result = try await useCase.execute()
            characters = result
        } catch {
            print(error)
        }
    }
}
```

---

## BaseUIComponents Usage

A pasta `BaseUIComponents` deve conter apenas componentes **genéricos e reutilizáveis**.

### ✅ Válido

- `PrimaryButtonView`
- `LabelView`
- `AsyncImageView`

### ❌ Inválido

- `CharacterHeaderView`
- `SearchEmptyView`

---

## Enum

Enums decodificáveis devem usar o protocolo `UnknownCaseRepresentable` para evitar falhas na decodificação.

### ✅ Válido

```swift
enum ContentType: String, Decodable, UnknownCaseRepresentable {
    case text
    case link
    case unknown

    static let unknownCase = Self.unknown
}
```

---

## Fixtures

Sempre crie **fixtures** para modelos usados em testes.

- Se o modelo for **público**, adicione em `TestUtils`.
- Caso contrário, **mantenha dentro do próprio módulo**.

---

## Async/Threading

Evite utilizar `DispatchQueue` diretamente em Views. Prefira usar `Task` e o contexto `@MainActor`.

---

## Layout & Preview

Sempre valide os layouts no `PreviewProvider` e em diferentes tamanhos de tela.

Evite hardcodes de espaçamentos e use modificadores como `.padding()`, `.frame()`, e `.aspectRatio()` corretamente.
