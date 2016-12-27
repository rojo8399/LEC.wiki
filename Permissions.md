Welcome to the LEC wiki!
<table>
	<tr>
		<th> Node </th>
		<th> Description </th>
	</tr>

	<tr>
		<td> lec.protect </td>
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
				<li>lec.create.*</li>
				<li>lec.modify</li>
				<li>lec.unlock</li>
				<li>lec.info</li>
				<li>lec.remove</li>
				<li>lec.flag.*</li>
			</ul>
		</td>
	</tr>
	
	<tr>
		<td> lec.deny </td>
		<td>
			Prevents players with this node from interacting with anything LEC can protect. For example, from opening or destroying protected and unprotected chests, furnaces, etc if protectable.
		</td>
	</tr>
	
	<tr>
		<td> lec.mod </td>
		<td>
			Allows the player to open any LEC protection, but does not give them destructive powers such as being able to remove a protection or access to <code>/lec admin</code>
		</td>
	</tr>
	
	<tr>
		<td> lec.admin </td>
		<td>
			Gives the player <b>absolute</b> access to LEC. It gives them <b>destructive</b> powers along with the ability to view <b>and remove</b> any protection at will. The player can essentially <b>delete every protection</b> if they are not careful with one command. They also have access to any command under <code>/lec admin</code>
		</td>
	</tr>
	
	<tr>
		<td> lec.shownotices </td>
		<td>
			Shows protection notices to the player. For example, when they click on a protection they can access, they will see `Notice: This XXXX is protected by YYY`. This is mainly useful for administrative roles so that you know that a chest you opened is protected by LEC and who it is protected by.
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
		<td> lec.admin.remove </td>
		<td>
			Allows the player to remove any protection using <code>/remove</code> or simply destroying the block normally.
		</td>
	</tr>
	
	<tr>
		<td> lec.admin.<code>command</code> </td>
		<td>
			Aside from <code>lec.admin.remove</code>, any other lec.admin permission only gives the command from <code>/lec admin</code>. <br/>
			For example, `lec.admin.cleanup` will give the player access to just <code>/lec admin cleanup</code>
		</td>
	</tr>
</table>