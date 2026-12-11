# ID reader .NET: Sample collection check

Matches the donor to the lab order when a sample is taken. I put this together in C# for ID reader .NET.

Capture at the collection desk, match against the order photo, then print the label.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## How to run it

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

Feel free to copy any of this into your own project.
