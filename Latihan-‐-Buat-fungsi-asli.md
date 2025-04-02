Dalam latihan ini, Anda membangun agen perjalanan yang membantu pengguna menemukan dan memesan penerbangan. Mari kita mulai!

# Siapkan lingkungan pengembangan Anda

Proyek awal tersedia untuk Anda gunakan untuk latihan ini. Gunakan langkah-langkah berikut untuk menyiapkan proyek awal:

> Anda harus menginstal Visual Studio Code dan .NET Framework 8.0 untuk menyelesaikan langkah-langkah ini. Anda mungkin juga perlu menginstal ekstensi Visual Studio Code C# Dev Kit.

1. Buka Visual Studio Code.

2. Di bawah bagian Visual Studio Code Start, pilih Kloning Repositori Git.

3. Di bilah URL, masukkan https://github.com/MicrosoftLearning/MSLearn-Develop-AI-Agents-with-Azure-OpenAI-and-Semantic-Kernel-SDK.git

4. Di File Explorer, buat folder baru di lokasi yang mudah ditemukan dan diingat, seperti folder di Desktop Anda.

5. Klik tombol Pilih sebagai Tujuan Repositori.

   Anda harus masuk ke GitHub agar berhasil mengkloning proyek.

6. Buka proyek di Visual Studio Code.

7. Buka file appsettings.json dan perbarui nilainya dengan modelId, titik akhir, dan kunci API Azure OpenAI Services Anda.

JSON
```
{
    "modelId": "gpt-35-turbo-16k",
    "endpoint": "",
    "apiKey": ""
}
```

8. Di Explorer, klik kanan folder M03-create-semantic-kernel-plugins/M03-Project dan klik Buka di Terminal Terintegrasi.

9. Perluas folder M03-create-semantic-kernel-plugins/M03-Project.

Anda akan melihat file "Program.cs".

Sekarang Anda siap untuk memulai latihan. Semoga sukses!

# Buat plugin pemesanan penerbangan

Dalam tugas ini, Anda membuat kelas plugin untuk agen perjalanan Anda. Kelas ini mencakup fungsi untuk mencari penerbangan yang tersedia dan memesan penerbangan yang dipilih untuk pengguna. Sebuah file disertakan dalam proyek yang berisi beberapa contoh informasi penerbangan.flights.json

1. Buka FlightBookingPlugin.cs di folder M03-Project.
2. Buat fungsi yang mencari penerbangan dengan memasukkan kode berikut

C#
```
public List<FlightModel> SearchFlights(string destination, string departureDate)
{
    // Filter flights based on destination
    return flights.Where(flight =>
        flight.Destination.Equals(destination, StringComparison.OrdinalIgnoreCase) &&
        flight.DepartureDate.Equals(departureDate)).ToList();
}
```

3. Tambahkan atribut ke fungsi Anda yang akan membantu AI memahami cara memanggil fungsi:

C#
```
[KernelFunction("search_flights")]
[Description("Searches for available flights based on the destination and departure date in the format YYYY-MM-DD")]
[return: Description("A list of available flights")]
public List<FlightModel> SearchFlights(string destination, string departureDate)
```

4. Tambahkan fungsi yang memperbarui penerbangan seperti yang dipesan untuk pengguna:

C#
```
public string BookFlight(int flightId)
{
    var flight = flights.FirstOrDefault(f => f.Id == flightId);
    if (flight == null)
    {
        return "Flight not found. Please provide a valid flight ID.";
    }

    if (flight.IsBooked)
    {
        return $"You've already booked this flight.";
    }

    flight.IsBooked = true;
    SaveFlightsToFile();

    return $"Flight booked successfully! Airline: {flight.Airline}, Destination: {flight.Destination}, Departure: {flight.DepartureDate}, Price: ${flight.Price}.";
}
```

5. Tambahkan atribut ke fungsi Anda yang akan membantu AI memahami cara memanggil fungsi:

C#
```
[KernelFunction("book_flight")]
[Description("Books a flight based on the flight ID provided")]
[return: Description("Booking confirmation message")]
```

6. Arahkan ke file Program.cs.

7. Tambahkan plugin Anda ke kernel dengan kode berikut:

C#
```
kernel.Plugins.AddFromType<FlightBookingPlugin>("FlightBooking");
```

8.  Tambahkan kode berikut untuk mengaktifkan pemanggilan fungsi otomatis:

C#
```
OpenAIPromptExecutionSettings openAIPromptExecutionSettings = new() 
{
    FunctionChoiceBehavior = FunctionChoiceBehavior.Auto()
};
```

9. Buat objek riwayat obrolan dan tambahkan perintah untuk memandu LLM:

C#
```
var history = new ChatHistory();
history.AddSystemMessage("The year is 2025 and the current month is January");
```

10. Masukkan kode berikut ke prompt untuk memicu fungsi:SearchFlights

C#
```
AddUserMessage("Find me a flight to Tokyo on the 19");
await GetReply();
GetInput();
await GetReply();
```

11. Untuk menguji kode Anda, buka folder M03-Project di terminal dan masukkan dotnet run

Anda akan melihat output yang mirip dengan berikut ini:

Hasil
```
User: Find me a flight to Tokyo on the 19
Assistant: I found a flight to Tokyo on January 19th. 

- Airline: Air Japan
- Price: $1200

Would you like to book this flight?
``` 

12. Masukkan "Ya" di terminal untuk memanggil fungsiBookFlight

Anda akan melihat output yang mirip dengan berikut ini:

Hasil
```
User: Yes
Assistant: Congratulations! Your flight to Tokyo on January 19th with Air Japan has been successfully booked. The total price for the flight is $1200.
```

Sekarang Anda berhasil menambahkan fungsi plugin ke kernel Anda yang dapat dipanggil secara otomatis. Kerja bagus!

