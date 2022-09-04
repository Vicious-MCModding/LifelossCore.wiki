Commands:
All start with /lifeloss

        givelives <players> <optional:amount> - Gives the players provided 1 life or <amount> lives.
        seelives <optional:players> - Shows your lives or the lives of the players provided.
        team
            create <name> - Creates a team if you are not already in one, unless you are an admin.
	    invite
                  send <targets> - Sends a team invite to the provided players.
                  accept - Accepts an invite.
            delete - Deletes your team if you are the owner.
            info <optional:name>- Shows the team name and its players, the name of the owner will be bolded. 
            leave - Leaves your team
            kick <targets> - Kicks the players from your team.
            promote <target> - Sets the target as team owner.
            admin - Various admin commands
                 <teamname>
                           delete - deletes the provided team.
                           join <optional:targets> - force joins the team or forces other users to join the team.
                           kick <targets> - Kicks the targets from the team.
        config
              <featurename> - Shows the value of a config feature.
                           <value> - Edits the value of a config feature, this saves the config.