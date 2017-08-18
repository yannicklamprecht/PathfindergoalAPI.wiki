```
        Player player = p /**/;
        Zombie zombie = player.getWorld().spawn(player.getLocation(), Zombie.class);
        Insentient insentient = PathfinderGoalAPI.getAPI().getPathfindeGoalEntity(zombie);
        insentient.getGoalSelector().addPathfinderGoal(0,
                new PathfinderGoalFollowEntity(insentient, player, 10, 1));

```