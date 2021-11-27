Step 1:

To start we need to load the references from EF Core. This is because EF Core as default don't load in relationships. To do this we need to override the Get methods:

```csharp
        public async override Task<IEnumerable<Booking>> GetAllAsync()
        {
            var output = await base.GetAllAsync();
            foreach (var item in output)
            {
                await GetDBContext().Entry(item).Collection(p => p.BookingItems).LoadAsync();
            }
            return output;
        }

        public async override Task<Booking> GetByIdAsync(int id)
        {
            var output = await base.GetByIdAsync(id);
            await GetDBContext().Entry(output).Collection(p => p.BookingItems).LoadAsync();
            return output;
        }
```
BookingRepository.cs

Here we're taking the output from the base method and then before returning it we load in the relationships. This needs to be done in a loop for the `GetAll` method but can be done in a single line for the `GetById` method.

To load relationships we need to get the DbContext and then say what we're loading relationships on. (Here `output` or `item`). Then we say that we want to load the collection of bookingitems.

Note:
To load singular references we need to use `.Reference(p => p.example)` and to load multiple layers deep we need to use the `Query` method along with `Include` and/or `ThenInclude`.

Example:

```csharp
            await GetDBContext().Entry(output).Collection(p => p.BookingItems).Query().Include(p => p.example).LoadAsync();
```

Step 2:

For the next step we need to add the information to the Dto we want to transport:

```csharp
    public class BookingDto
    {
        public int Id { get; set; }
        public DateTime StartTime { get; set; }
        public DateTime EndTime { get; set; }
        public IEnumerable<int> BookingItemIds { get; set; }
        public byte[] RowVersion { get; set; }
    }
```
BookingDto.cs

Here we added BookingItemIds

Step 3:

Now we need to add the configuration to the config to let Automapper understand how to map the classes:

```csharp
            CreateMap<Booking, BookingDto>()
                .ForMember(dest => dest.BookingItemIds, opt => opt.MapFrom(src => src.BookingItems.Select(item => item.Id)));
            CreateMap<BookingDto, Booking>()
                .ForMember(dest => dest.BookingItems, opt => opt.MapFrom(src => src.BookingItemIds.Select(id => new BookingItemDto { Id = id })));
```
BookingProfile.cs

This tells Automapper that the `BookingItemIds` needs to be filled with the ids from `BookingItems`. And when the information comes back in the ids can be converted to `BookingItemDto`´s where we fill in the id.