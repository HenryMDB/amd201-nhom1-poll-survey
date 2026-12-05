FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY VoteService/VoteService.csproj VoteService/
RUN dotnet restore VoteService/VoteService.csproj
COPY VoteService/ VoteService/
RUN dotnet publish VoteService/VoteService.csproj -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
EXPOSE 8080
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "VoteService.dll"]
