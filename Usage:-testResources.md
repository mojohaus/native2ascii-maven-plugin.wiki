      
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>native2ascii-maven-plugin</artifactId>
        <version>2.0-SNAPSHOT</version>
        <executions>
          <execution>
            <id>utf8-to-latin1</id>
            <goals>
              <goal>testResources</goal>
            </goals>
            <phase>process-test-resources</phase><!-- default -->
            <configuration>
              <srcDir>src/test/native2ascii</srcDir><!-- default -->
              <targetDir>${project.build.testOutputDirectory}</targetDir><!-- default -->
              <encoding>${project.build.sourceEncoding}</encoding><!-- default -->
              <includes>
                <include>**/*.properties</include><!-- default -->
              </includes>
              <excludes>
                <exclude></exclude><!-- nothing by default -->
              </excludes>
            </configuration>
          </execution>
        </executions>
      </plugin>
