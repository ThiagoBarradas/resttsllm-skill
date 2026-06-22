# TSL → Integration Tests — worked example (.NET / xUnit, default stack)

This is the canonical Step B target shape. Each TSL case becomes one `[Fact]` named `TC<id>_<Name>`, following AAA. Resources are created via the API (never assumed); each test uses fresh, unique data; reusable helpers handle creation/auth.

```csharp
// File: UsersIntegrationTests.cs

using Microsoft.AspNetCore.Mvc.Testing;
using System.Text.Json.Nodes;
using System.Net;
using System.Net.Http.Json;

namespace PeopleAPI.IntegrationTests
{
    public class UsersIntegrationTests : IClassFixture<WebApplicationFactory<Program>>
    {
        private readonly WebApplicationFactory<Program> _factory;
        private readonly HttpClient _client;

        public UsersIntegrationTests(WebApplicationFactory<Program> factory)
        {
            _factory = factory;
            _client = _factory.CreateClient();
        }

        // Reusable helper — create the resource the test needs (no assumed ids)
        private async Task<HttpResponseMessage> CreateUserAsync(string nickname, string password)
        {
            var request = new { nickname, password };
            return await _client.PostAsJsonAsync("/users", request);
        }

        private async Task<HttpResponseMessage> CreateTokenAsync(string nickname, string password)
        {
            var request = new { nickname, password };
            return await _client.PostAsJsonAsync("/users/token", request);
        }

        // Generate fresh, unique data per test (never reuse across tests)
        private static string UniqueNickname() => $"user_{Guid.NewGuid():N}".Substring(0, 16);

        [Fact]
        public async Task TC001_Create_User_When_Valid_Data_Returns_OK()
        {
            // arrange
            string nickname = UniqueNickname();
            string password = "ValidPass1";

            // act
            var response = await CreateUserAsync(nickname, password);

            // assert
            Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        }

        [Fact]
        public async Task TC002_Create_User_When_Nickname_Already_Exists_Returns_BadRequest()
        {
            // arrange
            string nickname = UniqueNickname();
            string password = "ValidPass1";
            await CreateUserAsync(nickname, password); // precondition: create it first

            // act
            var response = await CreateUserAsync(nickname, password); // duplicate

            // assert
            Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
        }

        [Fact]
        public async Task TC005_Create_User_When_Nickname_Is_Empty_String_Returns_BadRequest()
        {
            // arrange
            string nickname = "";
            string password = "ValidPass1";

            // act
            var response = await CreateUserAsync(nickname, password);

            // assert
            Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
        }

        // Example with body assertion + auth flow
        [Fact]
        public async Task TC010_Get_Token_When_Valid_Credentials_Returns_Token()
        {
            // arrange
            string nickname = UniqueNickname();
            string password = "ValidPass1";
            await CreateUserAsync(nickname, password);

            // act
            var response = await CreateTokenAsync(nickname, password);

            // assert
            Assert.Equal(HttpStatusCode.OK, response.StatusCode);
            var body = await response.Content.ReadFromJsonAsync<JsonObject>();
            Assert.False(string.IsNullOrEmpty(body!["token"]!.ToString()));
        }
    }
}
```

## Key patterns to preserve
- `IClassFixture<WebApplicationFactory<Program>>` + `HttpClient` for in-process integration testing.
- Private helpers for resource creation and authentication.
- Unique data per test (`UniqueNickname()` / unique email) so tests never collide.
- AAA comments; one `[Fact]` per TSL case; method name = `TC<id>_<Name>`.
- One test class per endpoint group (matches the TSL `group`).

## For other stacks (replace this file)
- **Java (REST Assured + JUnit):** `@Test TC001_...`, `given().body(...).when().post("/users").then().statusCode(200)`, helpers for creation/auth, fresh data per test.
- **Python (PyTest):** `def test_TC001_...():`, a `client` fixture (httpx/requests), helper functions for creation/auth, unique data per test.
Keep all hard constraints identical (AAA, create-don't-assume, unique data, full coverage, code-only).
