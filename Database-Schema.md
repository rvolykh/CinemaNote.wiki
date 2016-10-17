Welcome to the CinemaNote wiki!
# Database schema [Actual on 2016 October 13]

![schema](https://docs.google.com/uc?id=0Bwdw9xvrtBCJUWlaNmZVNkxkM3M)

<h2>Table LOC_FILM</h2>
<table class='bordered'>
<thead>
<tr><th colspan='4'><a name='LOC_FILM'>Columns</a></th></tr>
</thead>
<tbody>
	<tr>
		<td>*</td>
		<td><a name='LOC_FILM.FILM_ID'>FILM&#95;ID</a></td>
		<td> bigint   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>*</td>
		<td><a name='LOC_FILM.LANGUAGE'>LANGUAGE</a></td>
		<td> varchar&#40; 2 &#41;   DEFAULT 'EN' </td>
		<td>  </td>
	</tr>
	<tr>
		<td>*</td>
		<td><a name='LOC_FILM.TITLE'>TITLE</a></td>
		<td> varchar&#40; 50 &#41;   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td>
		<td><a name='LOC_FILM.DESCRIPTION'>DESCRIPTION</a></td>
		<td> varchar&#40; 2000 &#41;   </td>
		<td>  </td>
	</tr>
<tr><th colspan='4'>Indexes</th></tr>
	<tr>		<td>Pk</td><td>PK&#95;LOC&#95;FILM</td>
		<td> ON FILM&#95;ID&#44; LANGUAGE</td>
		<td>  </td>
	</tr>
<tr><th colspan='4'>Foreign Keys</th></tr>
	<tr>
		<td>&nbsp;</td><td>FK_LOC_FILM_FILM</td>
		<td > ( FILM&#95;ID ) ref <a href='#FILM'>FILM</a> (FILM&#95;ID) </td>
		<td>  </td>
	</tr>
</tbody>
</table>

<br/><br/>
<h2>Table FRIEND</h2>
<table class='bordered'>
<thead>
<tr><th colspan='4'><a name='FRIEND'>Columns</a></th></tr>
</thead>
<tbody>
	<tr>
		<td>&nbsp;</td>
		<td><a name='FRIEND.USER_ID'>USER&#95;ID</a></td>
		<td> bigint   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td>
		<td><a name='FRIEND.FRIEND_ID'>FRIEND&#95;ID</a></td>
		<td> bigint   </td>
		<td>  </td>
	</tr>
<tr><th colspan='4'>Indexes</th></tr>
	<tr>		<td>&nbsp;</td><td>FK&#95;FRIEND&#95;FRIEND&#95;ID&#95;USER&#95;INDEX&#95;7</td>
		<td> ON FRIEND&#95;ID</td>
		<td>  </td>
	</tr>
	<tr>		<td>&nbsp;</td><td>FK&#95;FRIEND&#95;USER&#95;ID&#95;USER&#95;INDEX&#95;7</td>
		<td> ON USER&#95;ID</td>
		<td>  </td>
	</tr>
<tr><th colspan='4'>Foreign Keys</th></tr>
	<tr>
		<td>&nbsp;</td><td>FK_FRIEND_FRIEND_ID_USER</td>
		<td > ( FRIEND&#95;ID ) ref <a href='#USER'>USER</a> (USER&#95;ID) </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>FK_FRIEND_USER_ID_USER</td>
		<td > ( USER&#95;ID ) ref <a href='#USER'>USER</a> (USER&#95;ID) </td>
		<td>  </td>
	</tr>
</tbody>
</table>

<br/><br/>
<h2>Table GENRE</h2>
<table class='bordered'>
<thead>
<tr><th colspan='4'><a name='GENRE'>Columns</a></th></tr>
</thead>
<tbody>
	<tr>
		<td>*</td>
		<td><a name='GENRE.GENRE_ID'>GENRE&#95;ID</a></td>
		<td> bigint   DEFAULT (NEXT VALUE FOR PUBLIC.SYSTEM_SEQUENCE_6C06E97B_A96D_4439_9DD8_0B61C4FEDF27) </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td>
		<td><a name='GENRE.NAME_ENG'>NAME&#95;ENG</a></td>
		<td> varchar&#40; 50 &#41;   </td>
		<td>  </td>
	</tr>
<tr><th colspan='4'>Indexes</th></tr>
	<tr>		<td>Pk</td><td>PK&#95;GENRE</td>
		<td> ON GENRE&#95;ID</td>
		<td>  </td>
	</tr>
</tbody>
</table>

<br/><br/>
<h2>Table LOC_GENRE</h2>
<table class='bordered'>
<thead>
<tr><th colspan='4'><a name='LOC_GENRE'>Columns</a></th></tr>
</thead>
<tbody>
	<tr>
		<td>*</td>
		<td><a name='LOC_GENRE.GENRE_ID'>GENRE&#95;ID</a></td>
		<td> bigint   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>*</td>
		<td><a name='LOC_GENRE.LANGUAGE'>LANGUAGE</a></td>
		<td> varchar&#40; 2 &#41;   DEFAULT 'EN' </td>
		<td>  </td>
	</tr>
	<tr>
		<td>*</td>
		<td><a name='LOC_GENRE.NAME'>NAME</a></td>
		<td> varchar&#40; 50 &#41;   </td>
		<td>  </td>
	</tr>
<tr><th colspan='4'>Indexes</th></tr>
	<tr>		<td>Pk</td><td>PK&#95;LOC&#95;GENRE</td>
		<td> ON GENRE&#95;ID&#44; LANGUAGE</td>
		<td>  </td>
	</tr>
<tr><th colspan='4'>Foreign Keys</th></tr>
	<tr>
		<td>&nbsp;</td><td>FK_LOC_GENRE_GENRE</td>
		<td > ( GENRE&#95;ID ) ref <a href='#GENRE'>GENRE</a> (GENRE&#95;ID) </td>
		<td>  </td>
	</tr>
</tbody>
</table>

<br/><br/>
<h2>Table USER</h2>
<table class='bordered'>
<thead>
<tr><th colspan='4'><a name='USER'>Columns</a></th></tr>
</thead>
<tbody>
	<tr>
		<td>*</td>
		<td><a name='USER.USER_ID'>USER&#95;ID</a></td>
		<td> bigint   DEFAULT (NEXT VALUE FOR PUBLIC.SYSTEM_SEQUENCE_D7EAEF92_56C8_4FC7_A2B9_CD4492DB8082) </td>
		<td>  </td>
	</tr>
	<tr>
		<td>*</td>
		<td><a name='USER.NAME'>NAME</a></td>
		<td> varchar&#40; 50 &#41;   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>*</td>
		<td><a name='USER.EMAIL'>EMAIL</a></td>
		<td> varchar&#40; 50 &#41;   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>*</td>
		<td><a name='USER.PASSWORD'>PASSWORD</a></td>
		<td> varchar&#40; 50 &#41;   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>*</td>
		<td><a name='USER.LANGUAGE'>LANGUAGE</a></td>
		<td> varchar&#40; 2 &#41;   DEFAULT 'EN' </td>
		<td>  </td>
	</tr>
	<tr>
		<td>*</td>
		<td><a name='USER.ROLE'>ROLE</a></td>
		<td> varchar&#40; 20 &#41;   DEFAULT 'user' </td>
		<td>  </td>
	</tr>
<tr><th colspan='4'>Indexes</th></tr>
	<tr>		<td>Pk</td><td>PK&#95;USER</td>
		<td> ON USER&#95;ID</td>
		<td>  </td>
	</tr>
</tbody>
</table>

<br/><br/>
<h2>Table FILM</h2>
<table class='bordered'>
<thead>
<tr><th colspan='4'><a name='FILM'>Columns</a></th></tr>
</thead>
<tbody>
	<tr>
		<td>*</td>
		<td><a name='FILM.FILM_ID'>FILM&#95;ID</a></td>
		<td> bigint   DEFAULT (NEXT VALUE FOR PUBLIC.SYSTEM_SEQUENCE_2845AE40_4449_43DE_9367_B052886D8EDF) </td>
		<td>  </td>
	</tr>
	<tr>
		<td>*</td>
		<td><a name='FILM.TITLE_ENG'>TITLE&#95;ENG</a></td>
		<td> varchar&#40; 50 &#41;   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td>
		<td><a name='FILM.GENRE_ID'>GENRE&#95;ID</a></td>
		<td> bigint   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td>
		<td><a name='FILM.RELEASE_DATE'>RELEASE&#95;DATE</a></td>
		<td> date   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td>
		<td><a name='FILM.DESCRIPTION_ENG'>DESCRIPTION&#95;ENG</a></td>
		<td> varchar&#40; 2000 &#41;   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td>
		<td><a name='FILM.USER_ID'>USER&#95;ID</a></td>
		<td> bigint   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td>
		<td><a name='FILM.CONFIRMED'>CONFIRMED</a></td>
		<td> boolean   </td>
		<td>  </td>
	</tr>
<tr><th colspan='4'>Indexes</th></tr>
	<tr>		<td>Pk</td><td>PK&#95;FILM</td>
		<td> ON FILM&#95;ID</td>
		<td>  </td>
	</tr>
	<tr>		<td>&nbsp;</td><td>FK&#95;FILM&#95;USER&#95;INDEX&#95;2</td>
		<td> ON USER&#95;ID</td>
		<td>  </td>
	</tr>
<tr><th colspan='4'>Foreign Keys</th></tr>
	<tr>
		<td>&nbsp;</td><td>FK_FILM_USER</td>
		<td > ( USER&#95;ID ) ref <a href='#USER'>USER</a> (USER&#95;ID) </td>
		<td>  </td>
	</tr>
</tbody>
</table>

<br/><br/>
<h2>Table FILM_GENRE</h2>
<table class='bordered'>
<thead>
<tr><th colspan='4'><a name='FILM_GENRE'>Columns</a></th></tr>
</thead>
<tbody>
	<tr>
		<td>&nbsp;</td>
		<td><a name='FILM_GENRE.FILM_ID'>FILM&#95;ID</a></td>
		<td> bigint   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td>
		<td><a name='FILM_GENRE.GENRE_ID'>GENRE&#95;ID</a></td>
		<td> bigint   </td>
		<td>  </td>
	</tr>
<tr><th colspan='4'>Indexes</th></tr>
	<tr>		<td>&nbsp;</td><td>FK&#95;FILM&#95;GENRE&#95;FILM&#95;INDEX&#95;7</td>
		<td> ON FILM&#95;ID</td>
		<td>  </td>
	</tr>
	<tr>		<td>&nbsp;</td><td>FK&#95;FILM&#95;GENRE&#95;GENRE&#95;INDEX&#95;7</td>
		<td> ON GENRE&#95;ID</td>
		<td>  </td>
	</tr>
<tr><th colspan='4'>Foreign Keys</th></tr>
	<tr>
		<td>&nbsp;</td><td>FK_FILM_GENRE_FILM</td>
		<td > ( FILM&#95;ID ) ref <a href='#FILM'>FILM</a> (FILM&#95;ID) </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>FK_FILM_GENRE_GENRE</td>
		<td > ( GENRE&#95;ID ) ref <a href='#GENRE'>GENRE</a> (GENRE&#95;ID) </td>
		<td>  </td>
	</tr>
</tbody>
</table>

<br/><br/>
<h2>Table USER_FILM</h2>
<table class='bordered'>
<thead>
<tr><th colspan='4'><a name='USER_FILM'>Columns</a></th></tr>
</thead>
<tbody>
	<tr>
		<td>*</td>
		<td><a name='USER_FILM.FILM_ID'>FILM&#95;ID</a></td>
		<td> bigint   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>*</td>
		<td><a name='USER_FILM.USER_ID'>USER&#95;ID</a></td>
		<td> bigint   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td>
		<td><a name='USER_FILM.REVISION_DATE'>REVISION&#95;DATE</a></td>
		<td> date   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td>
		<td><a name='USER_FILM.MESSAGE'>MESSAGE</a></td>
		<td> varchar&#40; 2000 &#41;   </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td>
		<td><a name='USER_FILM.FAVORITE'>FAVORITE</a></td>
		<td> boolean   </td>
		<td>  </td>
	</tr>
<tr><th colspan='4'>Indexes</th></tr>
	<tr>		<td>Pk</td><td>PK&#95;USER&#95;FILM</td>
		<td> ON FILM&#95;ID&#44; USER&#95;ID</td>
		<td>  </td>
	</tr>
	<tr>		<td>&nbsp;</td><td>FK&#95;USER&#95;FILM&#95;USER&#95;INDEX&#95;B</td>
		<td> ON USER&#95;ID</td>
		<td>  </td>
	</tr>
<tr><th colspan='4'>Foreign Keys</th></tr>
	<tr>
		<td>&nbsp;</td><td>FK_USER_FILM_FILM</td>
		<td > ( FILM&#95;ID ) ref <a href='#FILM'>FILM</a> (FILM&#95;ID) </td>
		<td>  </td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>FK_USER_FILM_USER</td>
		<td > ( USER&#95;ID ) ref <a href='#USER'>USER</a> (USER&#95;ID) </td>
		<td>  </td>
	</tr>
</tbody>
</table>
