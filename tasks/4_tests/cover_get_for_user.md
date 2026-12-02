# Cover The `GetGoalsForUser` Route
- [ ] Arrange and Act using `Get` as a model
- [ ] Assert that:
    - [ ] `result` is not null
- [ ] For each `goal` in `result`, assert that:
    - [ ] It is assignable from `Goal`
    - [ ] It has the expected `UserId`


```cs
public class GoalControllerTests
{
    
[Fact]
public async void GetForUser()
{
    // Arrange
    var goals = collections.GetGoals();
    var users = collections.GetUsers();

    IGoalsService goalsService =
        new FakeGoalsService(goals, goals[0]);

    IUsersService usersService =
        new FakeUsersService(users, users[0]);

    GoalController controller =
        new(goalsService, usersService);

    // Act
    var httpContext =
        new Microsoft.AspNetCore.Http.DefaultHttpContext();

    controller.ControllerContext.HttpContext = httpContext;

    var result = await controller.GetForUser(
        goals[0].UserId!
    );

    // Assert
    Assert.NotNull(result);

    foreach (Goal goal in result!)
    {
        Assert.IsAssignableFrom<Goal>(goal);
        Assert.Equal(goals[0].UserId, goal.UserId);
    }
}

}

```
