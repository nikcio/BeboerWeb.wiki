Step 1:

Create the method you wish to use in the repository that the controller uses.

```csharp
public virtual async Task<BookingItem> GetAllBookings(int bookingItemId)
        {
            try
            {
                return await dbSet.Include(item => item.Bookings).FirstOrDefaultAsync(item => item.Id == bookingItemId);
            }
            catch (Exception e)
            {
                logger.LogError(e, $"Failed GetAllBookingWindowsForBookingItem {typeof(BookingItem)}");
                throw new TaskCanceledException("Task failed");
            }
        }
```
BookingItemRepository.cs

Step 2:

Add the method you wish to use to the service that the controller uses:

```csharp
public async Task<IServiceResponse<BookingItem>> GetAllBookings(int bookingItemId)
        {
            return await ExecuteServiceTask(async () =>
            {
                return await repository.GetAllBookings(bookingItemId);
            }, StatusCode.Success);
        }
```
BookingItemService.cs

Step 3:

Add the method to the controller:

```csharp
[HttpGet("GetAllBookings/{bookingItemId}")]
        public virtual async Task<ActionResult<BookingItemBookingsDto>> GetAllBookings(int bookingItemId)
        {
            var serviceResponse = await service.GetAllBookings(bookingItemId);
            return CreateResponse<BookingItem, BookingItemBookingsDto>(serviceResponse);
        }
```
BookingItemController.cs

In this example I've also created a new Dto class to include the extra data that I wish to use in this method. To add this we need to make the following changes:

Bonus 1:

```csharp
public class BookingItemBookingsDto
    {
        public int Id { get; set; }
        public string Title { get; set; }
        public string Description { get; set; }
        public double Price { get; set; }
        public IEnumerable<BookingDto> Bookings { get; set; }
        public byte[] RowVersion { get; set; }
    }
```
BookingItemBookingsDto.cs

Bonus 2:

Then we need to add the automapper profile to make sure the controller can map the domain class to the dto class and vice versa:

```csharp
            CreateMap<BookingItem, BookingItemBookingsDto>();
            CreateMap<BookingItemBookingsDto, BookingItem>();
```
BookingsProfile.cs
