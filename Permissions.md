Welcome to the LEC wiki!
<table>
	<tr>
		<th> Node </th>
		<th> Description </th>
	</tr>

	<tr>
		<td> lwc.protect </td>
		<td>
			The main permission node that should be given to players. It allows players to:
			<ul>
				<li>Create and remove their own protections</li>
				<li>Viewing the owner of any protection</li>
				<li>Setting non-Admin flags and modes</li>
				<li>Unlock password-protected chests</li>
			</ul>
			This permission node is also effectively the same as the following permission nodes combined:
			<ul>
				<li>lwc.create.*</li>
				<li>lwc.modify</li>
				<li>lwc.unlock</li>
				<li>lwc.info</li>
				<li>lwc.remove</li>
				<li>lwc.flag.*</li>
			</ul>
		</td>
	</tr>
	
	<tr>
		<td> lwc.deny </td>
		<td>
			Prevents players with this node from interacting with anything LWC can protect. For example, from opening or destroying protected and unprotected chests, furnaces, etc if protectable.
		</td>
	</tr>
	
	<tr>
		<td> lwc.mod </td>
		<td>
			Allows the player to open any LWC protection, but does not give them destructive powers such as being able to remove a protection or access to <code>/lwc admin</code>
		</td>
	</tr>
	
	<tr>
		<td> lwc.admin </td>
		<td>
			Gives the player <b>absolute</b> access to LWC. It gives them <b>destructive</b> powers along with the ability to view <b>and remove</b> any protection at will. The player can essentially <b>delete every protection</b> if they are not careful with one command. They also have access to any command under <code>/lwc admin</code>
		</td>
	</tr>
	
	<tr>
		<td> lwc.shownotices </td>
		<td>
			Shows protection notices to the player. For example, when they click on a protection they can access, they will see `Notice: This XXXX is protected by YYY`. This is mainly useful for administrative roles so that you know that a chest you opened is protected by LWC and who it is protected by.
		</td>
	</tr>
</table>

## Advanced permissions

<table>
	<tr>
		<th> Node </th>
		<th> Description </th>
	</tr>

	<tr>
		<td> lwc.admin.remove </td>
		<td>
			Allows the player to remove any protection using <code>/remove</code> or simply destroying the block normally.
		</td>
	</tr>
	
	<tr>
		<td> lwc.admin.<code>command</code> </td>
		<td>
			Aside from <code>lwc.admin.remove</code>, any other lwc.admin permission only gives the command from <code>/lwc admin</code>. <br/>
			For example, `lwc.admin.cleanup` will give the player access to just <code>/lwc admin cleanup</code>
		</td>
	</tr>
</table>