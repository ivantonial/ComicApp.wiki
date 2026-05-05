# Arquitetura

Esta página descreve os padrões arquiteturais adotados no **ComicVineApp**.

---

## Architecture: MVVM-C

O projeto deve seguir o padrão **MVVM-C** (Model-View-ViewModel-Coordinator).

Cada tela deve ser uma **View SwiftUI** vinculada a um **ViewModel** responsável pela lógica de negócio e estado da UI.

---

## Use Cases

O padrão de **Use Case** é aplicável em operações de negócio e em chamadas de rede.

Cada Use Case deve ser implementado como uma classe ou struct independente, podendo ser reutilizada por múltiplos ViewModels.

### Exemplo

```swift
final class FetchCharactersUseCase {
    private let service: MarvelService

    init(service: MarvelService) {
        self.service = service
    }

    func execute() async throws -> [Character] {
        try await service.fetchCharacters()
    }
}
```

---

## Próximos passos

Veja também: [Padrões de Código](Padroes-de-Codigo) para as convenções de implementação que complementam este padrão arquitetural.
