**Seek**

    void Move(float a_deltaTime)
	{
		glm::vec3 dir = glm::normalize(currentNode->position - position);
		
		if (!reachedDestination)
			position = position + dir * speed * a_deltaTime;

